# 组织者说明：图像对比实验（第二轮，Kodak 版）

这份说明给组织实验的人（你）看：怎么把实验发布到 GitHub、怎么发链接、怎么收结果。
参与者看的是网站上的图文教程 `guide.html`，不用看这份。

## 0. 总览

- 每人**约 8 分钟**：4 道练习题，然后 52 道正式题（Kodak 的 24 张照片，每张在两种压缩程度下各出现一次，两次之间隔开；加 4 道注意力检查），中间不用休息。
- 一共 **84 个专属链接**（S01–S84，见 `links.csv`）。**按顺序发，一人一个**：先发 S01，再发 S02……
  这样每种压缩方法、每一档对比都能被均匀地看到。
- 目标：**50–80 份合格结果**（至少 48 份；72 份左右最好）。
- 先找 **2 位**（不是本研究作者的人）试做，把结果交给 Claude 检查，没问题再大规模发。
- **答案文件 `ERG_S4_key.json` 不在这个文件夹里，也绝不能上传。** 它只留在你自己的电脑上（研究文件夹的 `cluster_results/` 里），分析时才用。
- 正式招募之前，伦理审批要先批下来（第 2 步填进 `config.js`）。

## 1. 发布到 GitHub（只做一次，约 20 分钟）

### 1.1 新建仓库

1. 登录 GitHub（fengyurenpingsheng），打开 <https://github.com/new>。
2. **Repository name** 填 `image-comparison-study-2`。
3. 选 **Public**（免费的 GitHub Pages 只支持公开仓库）。
4. **不要**勾选 "Add a README file"，其他选项也都不用选。
5. 点 **Create repository**。

### 1.2 把网站文件推送上去（Mac 终端）

网站一共约 400–500 MB（约 800 张图片），所以分批推送，中途断了也不怕。
先进入网站文件夹（`study_site_s4b`）：在终端里输入 `cd`（后面加一个空格），把 Finder 里的这个文件夹拖进终端窗口，按回车。然后整段复制运行：

```bash
git init
git config user.name "Haisheng Fu"
git config user.email "35984224+fengyurenpingsheng@users.noreply.github.com"
git config http.postBuffer 524288000
git branch -M main
git remote add origin https://github.com/fengyurenpingsheng/image-comparison-study-2.git
git add . ':!stim'
git commit -m "Image comparison study, round 2"
git push -u origin main
for p in 0 1 2 3 4 5 6 7 8 9 a b c d e f; do
  git add stim/$p*.png && git commit -q -m "Pictures $p" && git push || break
done
git status --short | head
```

- 最后一行什么都不显示，就说明全部推上去了。如果某一批推送失败，再运行一次 `git push`，然后把上面的 `for` 循环再运行一遍（已经推过的会自动跳过）。
- 邮箱用的是你 GitHub 账号自带的"不公开邮箱"（noreply），提交会记在你的账号下，贡献者只有你一个人。
- **如果提示输入用户名和密码**：GitHub 已经不接受账户密码了。装 GitHub 命令行工具并登录一次：

  ```bash
  brew install gh
  gh auth login        # 依次选：GitHub.com → HTTPS → Yes → Login with a web browser，按提示在浏览器里确认
  git push -u origin main
  ```

### 1.3 打开 GitHub Pages（让它变成网站）

1. 打开仓库页面 <https://github.com/fengyurenpingsheng/image-comparison-study-2> → 上方 **Settings** → 左边栏 **Pages**。
2. **Build and deployment** 下的 **Source** 选 **Deploy from a branch**。
3. **Branch** 选 `main`，文件夹选 `/ (root)`，点 **Save**。
4. 等 1–3 分钟后刷新，页面上方会出现：Your site is live at <https://fengyurenpingsheng.github.io/image-comparison-study-2/>
5. 自己试做一遍：打开 <https://fengyurenpingsheng.github.io/image-comparison-study-2/?set=S84>（用最后一个编号试，不占用前面的编号），
   再看看教程 <https://fengyurenpingsheng.github.io/image-comparison-study-2/guide.html>。自己试的结果不用发。

## 2. 填写设置（config.js）

用文本编辑器打开网站文件夹里的 `config.js`，只改引号里的文字：

- `contact_zh` / `contact_en`：你的联系方式（例如邮箱或微信号）。参与者在说明页和结束页会看到，用来提问和发结果文件。
- `ethics_zh` / `ethics_en`：伦理审批批下来以后，填一句话和批准编号。
- `upload_url`：自动提交的地址，可选，见第 3 步；不用就留空。

改完推送（先像 1.2 那样进入网站文件夹）：

```bash
git add config.js
git commit -m "Update settings"
git push
```

一两分钟后网站会更新（浏览器里按住 Shift 再点刷新）。

## 3. （可选）自动收集结果

不设置也完全可以：参与者会下载结果文件，再发给你。
想让结果自动存到你的 Google Drive，按 `collect/README.md` 做（约 10 分钟）。中国大陆访问不了 Google，那边的参与者还是会被提示发文件。

## 4. 发链接

- 每人的链接 = 网址 + `links.csv` 里的后缀，例如 `https://fengyurenpingsheng.github.io/image-comparison-study-2/?set=S01`。
- **按顺序发**（S01、S02、S03……），一人一个。在你自己的电脑上记一张"编号—发给谁"的表（不要上传）。
- 没做完、或者结果不合格的编号，记下来，最后再发给新的人。
- 可以直接复制下面这段话（把链接换成对应编号的）：

  > 你好！我在做一个图像压缩质量的研究，想请你帮忙做一个约 8 分钟的小实验：看两张压缩过的照片，选出哪一张更接近原图。
  > 需要用带键盘的电脑（手机不行），屏幕至少 1600×900。你的专属链接：https://fengyurenpingsheng.github.io/image-comparison-study-2/?set=S01
  > 做完会下载一个结果文件，请发回给我。谢谢！
  >
  > Hi! I am running a short study on image compression quality (about 8 minutes): you compare two compressed photos and pick the one closer to the original.
  > It needs a computer with a keyboard (no phones) and a screen of at least 1600×900. Your personal link: https://fengyurenpingsheng.github.io/image-comparison-study-2/?set=S01
  > At the end a result file is downloaded; please send it back to me. Thank you!

## 5. 收结果、检查

1. 把收到的 `image_study_….json` 文件都放进研究文件夹的 `subj_s4b_results/`（没有就新建）。
2. 在网站文件夹里运行（把文件夹拖进终端就能得到路径）：

   ```bash
   python3 tools/check_results.py "<研究文件夹>/subj_s4b_results"
   ```

   每份结果一行：答了多少题、注意力检查、每题中位用时、结论。合格的标准和分析程序一样：做完、注意力检查至少 3/4 正确、每题中位用时至少 0.6 秒。
3. 合格的够 50 份以上，告诉 Claude，Claude 用答案文件来分析（`s4_analyze.py`）。

## 6. 注意

- 不要把 `ERG_S4_key.json`、参与者的结果文件、"编号—名字"表放进这个网站文件夹，也不要推送到 GitHub。
- 网站上的图片文件名是随机编号，看不出是哪种压缩方法；页面和代码里也没有压缩方法的名字。
