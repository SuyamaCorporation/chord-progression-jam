# コード進行ジャム (chord-progression-jam)

F:audio / 遊びバケット / 通番 #43 / 2026-05-27 cycle2

## 概要

定番のコード進行4種類をブラウザで鳴らせる音楽プレイヤー。
キー（C〜B 7種）と BPM（60-180）を切り替えて気軽にジャムれる。

## 機能

- 4種のコード進行カード
  - **I-V-vi-IV** — 王道ポップ（カノン進行）
  - **ii-V-I** — ジャズ基本
  - **I-IV-V** — ブルース・ロック
  - **I-vi-IV-V** — 50年代ドゥーワップ
- キー選択（C/D/E/F/G/A/B）
- BPM スライダー（60〜180）
- Web Audio 純合成（sine + triangle 重ね和音）
- 再生中コードに glow + ビートパルス
- 設定を localStorage に保存

## 操作

- コード進行カードをクリックして選択
- キーボタンでキー切替
- BPM スライダーで速度調整
- 「▶ 再生」で開始、`Space` キーでも再生/停止トグル

## ビジュアル

- 紫青4色グラデ背景（indigo→blue→sky）
- 再生中コードに黄グラデ pill + glow
- ビートパルス 4個 (yellow glow on)
- アクティブカードに yellow リング

## 音響設計

- Root + 3rd + 5th のトライアド
- sine 波（基音）+ triangle 波（オクターブ上煌めき）
- ADSR: attack 20ms / decay → 0 over beat duration
- 進行で V以上のコードは1オクターブ下げて低音域を確保
- 1コード=2拍長

## a11y

- BPM スライダーに `aria-label`
- キー radiogroup（`role="radiogroup"` + 各 `role="radio"`）
- コードカードに `role="button"` + `tabindex="0"` + `aria-label`
- 再生ボタン aria-label「再生または停止」
- キーボード操作: Space / Enter

## localStorage

- `chord-progression-jam:settings` — `{ key, prog, bpm }`

## autoplay 対応

- AudioContext は `new (window.AudioContext || window.webkitAudioContext)()` で初期化
- 再生ボタンクリック時に `ctx.resume()` 呼び出し
- 初期化はユーザ操作後（first user gesture 内）

## 倫理ガード

商標・詐欺・海賊・暴力要素なし。コード進行は音楽理論の一般的記号のみ。

## 依存

Tailwind CDN のみ。外部APIなし、音源ファイルなし、純合成。
