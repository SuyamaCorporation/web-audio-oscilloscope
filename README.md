# Web Audio オシロスコープ & 周波数スペクトラム

WebAudio APIを使い、複数オシレーターの波形をリアルタイムでオシロスコープ表示しFFTスペクトラムを描画する音楽理論学習ツール。

## 機能
- 4種の波形（sine正弦/triangle三角/square矩形/sawtooth鋸歯）対応
- 複数オシレーター重畳（和音生成）
- 上段：時間ドメイン波形（オシロスコープ）Canvas描画
- 下段：周波数スペクトラム（FFT）Canvas描画
- 各オシレーターの周波数（20〜2000Hz）・音量・波形タイプを独立コントロール
- マスターゲイン調整
- ダークテーマのビジュアル設計

## 技術
- HTML/CSS/JavaScript（静的SPA）
- Tailwind CSS CDN
- WebAudio API（AnalyserNode, OscillatorNode, GainNode）
- localStorage永続化
