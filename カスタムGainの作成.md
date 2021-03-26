本AUTDライブラリでは, 振動子の位相･振幅データをまとめたものをGainと呼びます.

`autd::gain::Gain`クラスを継承したクラスを作成することで, 独自のGainを作成することができます.

ここでは, 焦点を生成するGainを自分で定義してみましょう. (もちろん, これはautd::FocalPointGainと同等です.)
```cpp
class CustomFocus : public autd::gain::Gain {
 public:
  static autd::GainPtr Create(autd::Vector3 point) {
    auto gain = std::make_shared<CustomFocus>();
    gain->_point = point;
    return gain;
  }

  void Build() override {
    if (this->built()) return;

    auto geometry = this->geometry();

    this->_data.clear();
    const auto ndevice = geometry->num_devices();
    this->_data.resize(ndevice);

    const auto ULTRASOUND_WAVELENGTH = geometry->wavelength();
    const uint16_t duty = 0xFF00;
    for (size_t dev = 0; dev < geometry->num_devices(); dev++)
      for (size_t i = 0; i < autd::NUM_TRANS_IN_UNIT; i++) {
        const auto trp = geometry->position(dev, i);
        const auto dist = (trp - this->_point).norm();
        const auto f_phase = fmod(dist, ULTRASOUND_WAVELENGTH) / ULTRASOUND_WAVELENGTH;
        const auto phase = static_cast<uint16_t>(round(255 * (1 - f_phase)));
        this->_data[dev][i] = duty | phase;
      }

    this->_built = true;
  }

 private:
  autd::Vector3 _point;
};
```

`Create`関数は適当です, ここでは, 焦点位置を引数に指定するようにしました.
デバイスに位相･振幅データを送る`AppendGainSync()`関数の引数は`autd::GainPtr`なので, これを返すようなファクトリ関数を適当に作ってください.
なお, `autd::GainPtr`は`std::shared_ptr<autd::gain::Gain>`のエイリアスです.

`Build()`関数は, デバイスにデータを送る前に内部で呼び出されます.
ここで, `Gain::_data`に位相･振幅データを入れておきます.

`Build()`は`AppendGain`のたびに呼ばれるので, すでにビルド済みの場合はパスします.
```cpp
        if (this->built()) return;
```

まず, 位相･振幅データ`_data`を初期化します.
`_data`の型は`std::vector<std::array<uint16_t, NUM_TRANS_IN_UNIT>>`です.
中身は各デバイスごとの16bit位相･振幅データ配列で, 上位8bitが振幅, 下位8bitが位相です.
```cpp
    auto geometry = this->geometry();

    this->_data.clear();
    const auto ndevice = geometry->num_devices();
    this->_data.resize(ndevice);
```

次に, 各振動子毎の位相を計算します.
位相振幅データはそれぞれ8bitです.
位相は0が0rad, 255が(2π * 255 / 256)radに対応します.
振幅は, 0がDuty比0%, 255が50%に対応します.
```cpp
    const auto ULTRASOUND_WAVELENGTH = geometry->wavelength();
    const uint16_t duty = 0xFF00;
    for (size_t dev = 0; dev < geometry->num_devices(); dev++)
      for (size_t i = 0; i < autd::NUM_TRANS_IN_UNIT; i++) {
        const auto trp = geometry->position(dev, i);
        const auto dist = (trp - this->_point).norm();
        const auto f_phase = fmod(dist, ULTRASOUND_WAVELENGTH) / ULTRASOUND_WAVELENGTH;
        const auto phase = static_cast<uint16_t>(round(255 * (1 - f_phase)));
        this->_data[dev][i] = duty | phase;
      }
```
振動子の位置は`geometry->position(device_index, transducer_index)`で取得できます.
距離に応じて, 位相遅れをもたせるので(1.0 - fphase)という処理が入ります.

あとは, これを出力するだけです.
```cpp
  const auto center = autd::Vector3(TRANS_SIZE_MM * ((NUM_TRANS_X - 1) / 2.0f), TRANS_SIZE_MM * ((NUM_TRANS_Y - 1) / 2.0f), 150.0f);
  auto g = CustomFocus::Create(center);
  autd->AppendGainSync(g);
``` 
