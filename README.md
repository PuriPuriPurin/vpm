# prprpurin VPM Listing

prprpurin の VRChat ワールド向けパッケージの VPM リストです。

VCC（または ALCOM）の Settings → Packages → Add Repository に、次の URL を入れてください。

```
https://puripuripurin.github.io/vpm/index.json
```

| パッケージ | 内容 |
|---|---|
| [Precise Ball Physics](https://github.com/PuriPuriPurin/PreciseBallPhysics)（`com.prprpurin.preciseballphysics`、旧名 BallSim） | UdonSharp で動く玉の精密な自前物理 |

## 更新のしかた（作者向け）

1. パッケージのリポジトリで `package.json` の version を上げ、Actions の「Build Release」を実行する。
2. このリポジトリの Actions で「Build Repo Listing」を実行する（`source.json` を変えて push したときは自動で動く）。
3. 新しいパッケージを足すときは、`source.json` の `githubRepos` に `PuriPuriPurin/<リポジトリ名>` を足す。
