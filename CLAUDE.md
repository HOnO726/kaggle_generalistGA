# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## リポジトリの現状

Kaggle コンペ「Generalist Gaming Agent」(https://www.kaggle.com/competitions/generalist-gaming-agent) 用の作業リポジトリ。現時点ではコードはなく、`kaggle-docs/` にコンペページの写し(overview / data / evaluation / rules)があるだけ。仕様の一次情報はこれらのファイルを参照すること。`data/` はコンペデータセットの展開先(現在は空、git 管理外にする想定)。

## コンペの要点

- 1 つのオフラインエージェントが 32 本のブラウザゲーム(10 ジャンル)を連続でプレイする。サンプルとして配布されるのは 4 本のみで、残り 28 本は評価時まで非公開。汎化が前提で、サンプルゲームへの過学習は意味が薄い。
- 各ゲーム 10 分間のゲーム時間。スコアは `min(1, max(0, (value - floor) / (human - floor)))` で、何もしない=0、人間ベースライン=1。Public LB は 16 本(サンプル 4 本を含む)の平均、Private LB は残り 16 本の平均。
- 提出は Notebook のみ:インターネット無効、実行 9 時間以内、GPU は RTX Pro 6000 (96 GB)。公開されている外部データ・学習済みモデルは使用可。1 日 5 提出、最終選択 2 つ、チーム最大 5 人。受賞時は MIT ライセンス。

## エージェントのインターフェース(データセットの `gga/` ハーネス)

提出ノートブックは `/kaggle/working/agent.py` に `Agent` クラスを書き出す:

```python
from gga.protocol import Action, Observation, ToolSpec

class Agent:
    def __init__(self): ...          # モデルのロード(全ゲーム開始前に 1 回)
    def step(self, obs: Observation, tools: list[ToolSpec]) -> Action: ...
```

- **1 インスタンスで 32 ゲームを順番にプレイする。** `obs.elapsed_s` が 0 付近に戻ったら新しいゲームなので、ゲームごとの状態をリセットする。
- 観測:`obs.image`(ビューポートサイズの JPEG。ピクセル座標=アクション座標)、`obs.frames`(前回の判断点以降のフレーム)、`obs.history`(最大 8 枚)、`obs.info`(`description`, `controls`, `remaining_s`, `width`, `height`)、`obs.last_action`(前回アクションの結果・拒否理由)。全フィールドは `gga/protocol.py` に記載。
- アクション(11 種):`click` `move` `drag` `scroll` `press_key` `hold_keys` `key_down` `key_up` `wait` `sequence`(最大 200 ステップ、思考中も実行される)`skip`。キー名は `gga.protocol.NAMED_KEYS`。
- タイミング:ゲームは待たない。20 FPS、判断点は 4 フレーム(200 ms)ごと。返答は到着後最初の判断点で反映。`skip` 以外の返答は実行中の入力を置き換えるので、入力を継続させたまま考えるときは `skip` を返す。
- 制約:起動(インストール、モデルサーバ、`Agent.__init__`)は 15 分以内。各 `step` は 90 秒以内(超えるとそのゲームは終了)。`step()` の例外や不正な返答は `skip` 扱い。
- ゲーム自体は決定的。ばらつきはエージェント側(サンプリング、応答時間)から生じる。

## コマンド

ローカル実行(スコアは出ない)。Python 3.11+、データセットのルートで:

```bash
pip install playwright==1.60.0 pillow
playwright install chromium
GGA_HEADLESS=1 python -m gga.game --game off_line --agent path/to/agent.py --minutes 1
```

## 提出ノートブックの構成

1. コンペデータセットと必要な重み/wheel をアタッチ(`kit/` に Playwright+Chromium と compressed-tensors のオフラインインストーラあり)。
2. モデルサーバ(vLLM, llama.cpp など)を使うなら localhost でバックグラウンド起動(15 分の起動時間に含まれる)。
3. `%%writefile /kaggle/working/agent.py` でエージェントを書き出す。
4. 最終セルで無条件に以下を実行(`KAGGLE_IS_COMPETITION_RERUN` で分岐する場合は else 側で `server.run_local_gateway()`):
   ```python
   from kaggle_evaluation.gga.gga_inference_server import GGAInferenceServer
   server = GGAInferenceServer()
   server.run()
   ```
