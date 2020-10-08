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
        const auto ndevice = geometry->numDevices();
        for (int i = 0; i < ndevice; i++) {
            this->_data[geometry->deviceIdForDeviceIdx(i)].resize(autd::NUM_TRANS_IN_UNIT);
        }

        const auto ntrans = geometry->numTransducers();
        for (int i = 0; i < ntrans; i++) {
            const auto trp = geometry->position(i);
            const auto dist = (trp - this->_point).l2_norm();
            const auto fphase = fmod(dist, autd::ULTRASOUND_WAVELENGTH) / autd::ULTRASOUND_WAVELENGTH;
            const auto phase = static_cast<uint8_t>(round(255.0 * (1.0 - fphase)));
            uint8_t D;
            uint8_t S = phase;
            autd::gain::AdjustAmp(0xFF, &D);
            this->_data[geometry->deviceIdForTransIdx(i)].at(i % autd::NUM_TRANS_IN_UNIT) = (static_cast<uint16_t>(D) << 8) + S;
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
`_data`の型は`std::map<int, std::vector<uint16_t>>`です.
Keyにはデバイス毎に割り振られるIDを使用します.
Valueには, 各デバイスごとの16bit位相･振幅データ配列で, 上位8bitが振幅, 下位8bitが位相です.
IDや接続されているデバイス等は, `geometry`から取得できます.
```cpp
        auto geometry = this->geometry();

        this->_data.clear();
        const auto ndevice = geometry->numDevices();
        for (int i = 0; i < ndevice; i++) {
            this->_data[geometry->deviceIdForDeviceIdx(i)].resize(autd::NUM_TRANS_IN_UNIT);
        }
```

次に, 各振動子毎の位相を計算します.
位相振幅データはそれぞれ8bitです.
位相は0が0rad, 255が(2π * 255 / 256)radに対応します.
振幅は, 0がDuty比0%, 255が50%に対応します.
```cpp
        const auto ntrans = geometry->numTransducers();
        for (int i = 0; i < ntrans; i++) {
            const auto trp = geometry->position(i);
            const auto dist = (trp - this->_point).l2_norm();
            const auto fphase = fmod(dist, autd::ULTRASOUND_WAVELENGTH) / autd::ULTRASOUND_WAVELENGTH;
            const auto phase = static_cast<uint8_t>(round(255.0 * (1.0 - fphase)));
            uint8_t D;
            uint8_t S = phase;
            autd::gain::AdjustAmp(0xFF, &D);
            this->_data[geometry->deviceIdForTransIdx(i)].at(i % autd::NUM_TRANS_IN_UNIT) = (static_cast<uint16_t>(D) << 8) + S;
        }
```
振動子の位置は`geometry->position(transducer_index)`で取得できます.
距離に応じて, 位相遅れをもたせるので(1.0 - fphase)という処理が入ります.
振動子の出力振幅はDuty比に対してほぼsinで比例します.
そのため, 出力をDuty比に変換するために, `AdjustAmp()`関数を使います.
第一引数は出力, 第2引数としてDuty比を参照渡しします.
なお, 今回は一律にMaxで出すので, 特に関係はないです.

あとは, これを出力するだけです.
```cpp
  auto center = autd::Vector3(TRANS_SIZE_MM * ((NUM_TRANS_X - 1) / 2.0), TRANS_SIZE_MM * ((NUM_TRANS_Y - 1) / 2.0), 150);
  auto g = CustomFocus::Create(center);
  autd->AppendGainSync(g);
``` 
