# 配方

配方也記作 ℞，是由 [東風破 `/plum/`](https://github.com/rime/plum)（[`rime-cli`](https://github.com/lotem/rime-cli)）所支持的 Rime 配置與數據分發形式。

配方可以用來安裝輸入方案、掛載詞庫與語言模型、修改配置補丁、實現自定義功能。

- 安裝配方管理器、常用命令與名錄配置：見 [東風破 `/plum/`](https://github.com/rime/plum)
- 瀏覽官方與社區配方：見 [rime.im/recipes](https://rime.im/recipes/)
- 設計與架構介紹：[《新一代 Rime 輸入法配方管理器：rime-cli 登場》](https://rime.im/blog/rime-recipe-manager/)
- `recipe.toml` / `catalog.toml` / `config.toml` 完整格式參考：[`docs/formats.md`](https://github.com/lotem/rime-cli/blob/master/docs/formats.md)

## 安裝與啓用

按 [東風破 `/plum/`](https://github.com/rime/plum) 說明安裝 `rime` 後，即可依配方標識下載並就地裝入本機前端（必選依賴自動解析，參數以空格分隔鍵值對）：

```sh
# 預設方案集或補丁型配方（目標方案已在方案列表中，可直接 --deploy 生效）
rime install :preset --deploy --frontend auto
rime install :octagram schema=luna_pinyin variant=hant --deploy --frontend auto

# 其他擴展方案或第三方配方倉庫
rime install <配方標識> --frontend auto
```

一般的擴展方案或第三方配方包**不會自動修改 `schema_list`**。安裝完成後，請按以下任一方式啓用所需方案標識（`schema_id`）再重新部署：

- **個人配方 `recipe.toml`**：在 `steps` 中用 `add = ["<schema_id>", ...]` 聲明自選方案列表（寫入 `default.custom.yaml` 的 `patch/schema_list`），執行 `rime install --deploy --frontend auto` 一步生效。
- **補丁文件追加**：保留 `prelude` 默認方案列表並額外追加時，在 [用戶文件夾](https://github.com/rime/home/wiki/UserData) 的 `default.custom.yaml` 中加入以下補丁，再執行 `rime deploy --frontend auto` 或於前端 [重新佈署](https://github.com/rime/home/wiki/CustomizationGuide)（小狼毫亦可在「方案選單設定」中勾選）：

```yaml
patch:
  schema_list/+:
    - schema: <schema_id>
```

## 用配方管理自定義配置

將所需輸入方案及自定義配置寫入一份可分享的 `recipe.toml`（可由 `rime new` 生成起步模板），即可一鍵應用、跨機還原或分享給他人。
（爲最大限度還原使用習慣，還需要另行同步用戶詞典的數據。）

以下示例 `recipe.toml` 爲 [鼠鬚管](https://github.com/rime/squirrel) 安裝輸入方案並修改個人偏好：

- 安裝「預設方案集」「國際音標」「繪文字」
- 方案選單設定爲啓用「地球拼音」「雲龍國際音標」
- 設定在「地球拼音」中列出繪文字候選
- 設定鼠鬚管的配色方案

```toml
[recipe]
id = "my-rime"
name = "我的 Rime 配置"
dependencies = [
  ":preset",
  "ipa",
  "emoji",
]

[[steps]]
add = ["terra_pinyin", "ipa_yunlong"]

[[steps]]
recipe = "emoji:customize"
params = { schema = "terra_pinyin" }

[[steps]]
patch = { config = "squirrel", key = "style/color_scheme", value = "aqua" }
```

在配方目錄下執行 `rime install --deploy --frontend auto`（可先加 `--dry-run` 預覽）；推送至 GitHub 後，換機或分享給他人時只需執行 `rime install <GitHub用戶名>/my-rime --deploy --frontend auto`。

> 若個人倉庫包含手寫 `*.custom.yaml` 補丁或 `custom_phrase.txt`，須在 `recipe.toml` 中以 `[install]` 顯式聲明（實例參考 [`lotem/my-rime`](https://github.com/lotem/my-rime)）；\
> 本機前端偏好與擴充名錄則另置於 `~/.rime/config.toml`（詳見 [`formats.md`](https://github.com/lotem/rime-cli/blob/master/docs/formats.md)）。

## 製作與分發配方倉庫

將輸入方案文件發佈於 GitHub 倉庫，他人即可通過 `rime install <方家>/<倉庫名> --frontend auto` 安裝（即使不含 `recipe.toml`，`rime-cli` 亦會自動靜態分析 YAML 依賴）。如需聲明依賴、自定義安裝規則或參數化子配方，可在倉庫根目錄運行 `rime new` 生成 `recipe.toml`；社區方案歡迎提交至 [`rime/plum`](https://github.com/rime/plum) 的 [`community.toml`](https://github.com/rime/plum/blob/master/community.toml)。

### 配方包 README 模板

配方倉庫的 `README.md` 宜只保留配方自身最重要且不易失效的信息，其餘安裝與配置說明統一指路至 [東風破 `/plum/`](https://github.com/rime/plum) 與本頁：

````markdown
# {{配方名稱}}

配方：℞ **`{{recipe}}`**

[Rime](https://rime.im) {{一句話定位說明}}

{{簡介}}

## 用法

{{使用說明}}

## 安裝

使用 [東風破 /plum/](https://github.com/rime/plum) 安裝：

```sh
rime install {{recipe}} --frontend auto
```

安裝後按需將方案加入方案列表並重新部署。更多用法，請參閱 [東風破](https://github.com/rime/plum)、[配方文檔](https://github.com/rime/home/wiki/Recipes)。更多配方見 [rime.im/recipes](https://rime.im/recipes/)。

## 授權條款

見 [LICENSE](LICENSE)
````

**套用要點**：

- `{{recipe}}`：官方名錄配方填簡寫（如 `prelude`、`luna-pinyin`、`bopomofo`）；第三方倉庫填完整名片 `<方家>/<倉庫名>`。
- 精簡內容：無需說明時直接省去 `{{簡介}}` 或 `## 用法`；必選依賴由 `rime-cli` 自動解析，不必重複羅列，亦不默認附加 `--deploy`。
- 特殊補充：僅在確有可選搭配（如反查詞典）或參數化補丁子配方（如 `rime install emoji:customize schema=luna_pinyin --deploy --frontend auto`）時，附註一行示例即可。
