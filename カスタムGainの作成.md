本AUTDライブラリでは, 振動子の位相･振幅データをまとめたものをGainと呼びます.

`autd::gain::Gain`クラスを継承したクラスを作成することで, 独自のGainを作成することができます.

ここでは, 焦点を生成するGainを自分で定義してみましょう. (もちろん, これはautd::gain::FocalPointと同等です.)
```cpp
class CustomFocus : public autd::gain::Gain {
 public:
  static autd::GainPtr create(const autd::Vector3& point) {
    auto gain = std::make_shared<CustomFocus>();
    gain->_point = point;
    return gain;
  }

  autd::Error calc(const autd::GeometryPtr& geometry) override {
    if (this->_built) return Ok(true);

    const auto wavelength = geometry->wavelength();
    for (size_t dev = 0; dev < geometry->num_devices(); dev++)
      for (size_t i = 0; i < autd::NUM_TRANS_IN_UNIT; i++) {
        const uint16_t duty = 0xFF00;
        const auto trp = geometry->position(dev, i);
        const auto dist = (trp - this->_point).norm();
        const auto f_phase = fmod(dist, wavelength) / wavelength;
        const auto phase = static_cast<uint16_t>(static_cast<int>((1.0 - f_phase) * 256.0) & 0x00FF);
        this->_data[dev][i] = duty | phase;
      }

    this->_built = true;
    return Ok(true);
  }

 private:
  autd::Vector3 _point;
};
```

`create`関数は適当です, ここでは, 焦点位置を引数に指定するようにしました.
デバイスに位相･振幅データを送る`Controller::send()`関数の引数は`autd::GainPtr`なので, これを返すようなファクトリ関数を適当に作ってください.
なお, `autd::GainPtr`は`std::shared_ptr<autd::gain::Gain>`のエイリアスです.

`calc(const autd::GeometryPtr&)`関数は, デバイスにデータを送る前に内部で呼び出されます.
ここで, `Gain::_data`に位相･振幅データを入れていきます.
なお, 返り値は`Error`型で, 計算に成功したかどうかを返します. 今回は失敗のしようがないので`Ok(true)`を返せばいいです.

`calc(const autd::GeometryPtr&)`は`AppendGain`のたびに呼ばれるので, すでにビルド済みの場合はパスします.
```cpp
    if (this->_built) return Ok(true);
```

次に, 各振動子毎の位相を計算します.
位相振幅データはそれぞれ8bitです. 上位8bitが振幅(Duty比), 下位8bitが位相です.
位相は0が0rad, 255が2π * 255/256 radに対応します.
振幅は, 0がDuty比1/512%, 255が(1+255)/512=50%に対応します.
```cpp
    const auto wavelength = geometry->wavelength();
    for (size_t dev = 0; dev < geometry->num_devices(); dev++)
      for (size_t i = 0; i < autd::NUM_TRANS_IN_UNIT; i++) {
        const uint16_t duty = 0xFF00;
        const auto trp = geometry->position(dev, i);
        const auto dist = (trp - this->_point).norm();
        const auto f_phase = fmod(dist, wavelength) / wavelength;
        const auto phase = static_cast<uint16_t>(static_cast<int>((1.0 - f_phase) * 256.0) & 0x00FF);
        this->_data[dev][i] = duty | phase;
      }
```
振動子の位置は`geometry->position(device_index, transducer_index)`で取得できます.
距離に応じて, 位相遅れをもたせるので(1.0 - fphase)という処理が入ります.

あとは, これを出力するだけです.
```cpp
  const auto g = CustomFocus::create(center);
  autd->send(g).unwrap();
``` 
