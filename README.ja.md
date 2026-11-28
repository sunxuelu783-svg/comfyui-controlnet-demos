# ComfyUI による ControlNet 画像生成の実践

[简体中文](README.md)

ComfyUI をローカル環境で動かし、写真を参考にした二つの画像生成ワークフローを作成しました。人物の骨格から水彩風のキャラクターを生成する例と、写真の輪郭を利用してレトロな宇宙ポスターに変換する例です。Windows 11、AMD Radeon 780M、ROCm 版 PyTorch、ComfyUI 0.31.0 の環境で、両方の画像生成を確認済みです。

## ワークフロー

| ファイル | 処理の流れ | 生成結果 |
| --- | --- | --- |
| [Pose_Watercolor.json](Pose_Watercolor.json) | ヨガの写真 → OpenPose の骨格画像 → 水彩イラスト | 緑色のマントを着た森の守護者を生成しました。両腕を広げた姿勢は反映されましたが、脚の一部が衣装に隠れ、元の写真ほど踏み込みは明確に見えません。 |
| [Space_Poster.json](Space_Poster.json) | 宇宙飛行士の写真 → Canny の輪郭画像と元画像のエンコード → レトロポスター | 写真をオレンジと紺を基調としたイラストに変換し、左の旗、右のロケット、右下のヘルメットのおおまかな配置を維持しました。 |

## 生成結果

| OpenPose・水彩風キャラクター | Canny・レトロな宇宙ポスター |
| --- | --- |
| ![森の守護者の水彩イラスト](Illustration_00001_.png) | ![レトロな宇宙ポスター](Poster_00001_.png) |

## 動作環境とモデル

ComfyUI を用意します。OpenPose を使うワークフローでは、[comfyui_controlnet_aux](https://github.com/Fannovel16/comfyui_controlnet_aux) と OpenPose の人体検出用の重みも必要です。Canny は ComfyUI の標準ノードを使用します。モデルを以下のディレクトリに配置し、ComfyUI を再起動してノードのファイル名を確認してください。

| ディレクトリ | ファイル | 用途 |
| --- | --- | --- |
| `models/checkpoints/` | `AnythingV5.safetensors` | 両ワークフローの SD1.5 ベースモデル |
| `models/loras/` | `Watercolor Clipart.safetensors` | イラストの水彩表現。ポスターでは初期設定でバイパス |
| `models/controlnet/` | `control_v11p_sd15_openpose_fp16.safetensors` | ポーズの制御 |
| `models/controlnet/` | `control_v11p_sd15_canny_fp16.safetensors` | 輪郭の制御 |

## 実行手順

1. 対応する JSON をダウンロードし、ComfyUI のキャンバスへドラッグします。下記の参照画像を、左上の画像読み込みノードからアップロードします。
2. **水彩イラスト**には、[Warrior II の出典](https://commons.wikimedia.org/wiki/File:Warrior_II.jpg) の [縮小版 JPG](https://raw.githubusercontent.com/jreinjr/yoga-pose-photos/main/warrior-2.jpg) を使います。ファイル名は `warrior-2.jpg` です。プロンプトと 512 × 768 の設定で実行すると、**Check detected skeleton** に骨格が表示され、生成画像が `output/Pose_Watercolor/` に保存されます。
3. **宇宙ポスター**には、[scikit-image の astronaut サンプル画像](https://scikit-image.org/docs/stable/api/skimage.data.html#skimage.data.astronaut) を使います。NASA の Eileen Collins の写真を `demo_astronaut.png` として保存し、アップロードします。サンプルは 512 × 512 です。実行すると **Preview extracted edges** に輪郭が表示され、生成画像が `output/Space_Poster/` に保存されます。
4. キャラクターや画風を変える場合は **Describe your character** または **Poster design** のプロンプトを編集します。どちらも参照画像を読み込むだけで実行でき、マスクの作成は不要です。

## 主な設定と確認方法

| 設定 | 水彩イラスト | 宇宙ポスター |
| --- | --- | --- |
| シード | 9468123 | 771049 |
| ControlNet の強度 / 適用範囲 | 0.90 / 0–0.85 | 0.65 / 0–0.80 |
| ノイズ除去強度 | 1.00。空の潜在画像から生成 | 0.78。元画像をエンコードして生成 |
| サンプリング | 24 ステップ、CFG 6、DPM++ 2M / Karras | 24 ステップ、CFG 6、DPM++ 2M / Karras |

ControlNet の効果を確認するには、参照画像・シード・プロンプト・ノイズ除去強度を固定したまま、ControlNet の強度だけを 0 にして比較します。脚の動きが見えにくい場合は、骨格プレビューを確認したうえで、短いマントや脚が見える衣装を指定します。ポスターに写真の細部が残りすぎる場合は、Canny の強度を少し下げるか、ノイズ除去強度を上げて、一項目ずつ比較します。

## 取り組みの成果

参照画像からポーズや輪郭を抽出し、生成条件に反映する処理を組み立てました。中間画像のプレビューから生成結果の保存までをローカル環境で実行し、ポーズと構図という異なる要素を制御できることを確認しました。

参照画像とモデルについては上記を参照してください。モデルの重みは別途用意し、利用・再配布の際は各配布元のライセンスに従ってください。

