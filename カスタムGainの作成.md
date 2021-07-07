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

    void calc(const autd::GeometryPtr& geometry) override {
        const auto wavelength = geometry->wavelength();
        for (size_t dev = 0; dev < geometry->num_devices(); dev++)
            for (size_t i = 0; i < autd::NUM_TRANS_IN_UNIT; i++) {
                const auto trp = geometry->position(dev, i);
                const auto dist = (trp - this->_point).norm();
                const auto phase = core::Utilities::to_phase(dist / wavelength);
                this->_data[dev][i] = core::Utilities::pack_to_u16(0xFF, phase);
            }

        this->_built = true;
    }

private:
    autd::Vector3 _point;
};

 private:
  autd::Vector3 _point;
};
```

`create`関数は適当です, ここでは, 焦点位置を引数に指定するようにしました.
デバイスに位相･振幅データを送る`Controller::send()`関数の引数は`autd::GainPtr`なので, これを返すようなファクトリ関数を適当に作ってください.
なお, `autd::GainPtr`は`std::shared_ptr<autd::gain::Gain>`のエイリアスです.

`calc(const autd::GeometryPtr&)`関数は, デバイスにデータを送る前に内部で呼び出されます.
ここで, `Gain::_data`に位相･振幅データを入れていきます.

次に, 各振動子毎の位相を計算します.
位相振幅データはそれぞれ8bitです. 上位8bitが振幅(Duty比), 下位8bitが位相です.
位相は0が0rad, 255が2π * 255/256 radに対応します.
振幅は, 0がDuty比`duty_offset`/512%, 255が(`duty_offset`+255)/512%に対応します.
(`duty_offset`はデフォルトは1です. Controller::set_duty_offset関数で0にすることもできます.)
```cpp
        const auto wavelength = geometry->wavelength();
        for (size_t dev = 0; dev < geometry->num_devices(); dev++)
            for (size_t i = 0; i < autd::NUM_TRANS_IN_UNIT; i++) {
                const auto trp = geometry->position(dev, i);
                const auto dist = (trp - this->_point).norm();
                const auto phase = core::Utilities::to_phase(dist / wavelength);
                this->_data[dev][i] = core::Utilities::pack_to_u16(0xFF, phase);
            }
```
振動子の位置は`geometry->position(device_index, transducer_index)`で取得できます.
ここでは,0-1で規格化された位相をAUTDの位相データに変換するためのユーティリティ関数`core::Utilities::to_phase`を用いています.
また, `core::Utilities::pack_to_u16`は2つの`uint8_t`の値を`uint16_t`にまとめるための関数です.

あとは, これを出力するだけです.
```cpp
  const auto g = CustomFocus::create(center);
  autd->send(g);
``` 
