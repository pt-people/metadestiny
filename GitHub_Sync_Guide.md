# Android项目绑定GitHub实现同步指南

## 一、初始化Git仓库

1. 打开命令行（PowerShell或Git Bash）
2. 导航到Android项目根目录：
```bash
cd c:\Tools\Android\Code\AndroidStudioCode
```
3. 初始化Git仓库：
```bash
git init
```
4. 检查初始化是否成功：
```bash
dir -Force  # 在PowerShell中查看是否有.git文件夹
# 或在Git Bash中使用：ls -la
```
如果看到.git文件夹，说明初始化成功。

## 二、配置Git用户信息

1. 设置全局用户名和邮箱：
```bash
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的GitHub邮箱"
```
2. 验证配置：
```bash
git config --list
```
确保能看到user.name和user.email的正确配置。

## 三、创建GitHub仓库

1. 登录GitHub账号
2. 点击右上角"+"号，选择"New repository"
3. 填写仓库信息：
   - Repository name: 建议与项目名称一致
   - Description: 项目描述
   - Visibility: 选择Public或Private
4. 点击"Create repository"
5. 复制仓库的HTTPS或SSH URL（后面会用到）

## 四、关联本地仓库与GitHub远程仓库

1. 添加远程仓库：
```bash
git remote add origin https://github.com/你的用户名/仓库名称.git
# 或使用SSH:
# git remote add origin git@github.com:你的用户名/仓库名称.git
```
2. 验证远程仓库配置：
```bash
git remote -v
```
应该能看到origin和对应的URL。

## 五、首次提交和推送

1. 查看当前文件状态：
```bash
git status
```
2. 添加所有文件到暂存区：
```bash
git add .
```
3. 提交文件：
```bash
git commit -m "Initial commit"
```
4. 推送本地分支到远程仓库：
```bash
git push -u origin main
```
如果是首次使用HTTPS URL，会提示输入GitHub用户名和密码（建议使用个人访问令牌）。

## 六、配置Android Studio的Git集成

1. 打开Android Studio，加载项目
2. 点击"File > Settings > Version Control > Git"
3. 确保"Path to Git executable"指向正确的Git安装路径
4. 点击"Test"验证Git配置
5. 点击"OK"保存设置

## 七、使用Android Studio进行版本控制

### 1. 提交更改
- 在项目视图中右键点击项目，选择"Git > Commit Directory"
- 选择要提交的文件，填写提交信息
- 点击"Commit"或"Commit and Push"

### 2. 推送更改
- 点击菜单栏"VCS > Git > Push"
- 确认推送信息，点击"Push"

### 3. 拉取更新
- 点击菜单栏"VCS > Git > Pull"
- 选择要拉取的分支，点击"Pull"

### 4. 解决冲突
如果多人协作时出现冲突：
- Android Studio会标记冲突文件
- 打开冲突文件，编辑解决冲突
- 标记为已解决，然后提交更改

## 八、配置SSH密钥（可选但推荐）

1. 生成SSH密钥：
```bash
ssh-keygen -t ed25519 -C "你的GitHub邮箱"
```
2. 按Enter键使用默认位置和空密码
3. 复制公钥：
```bash
# 在PowerShell中
Get-Content ~/.ssh/id_ed25519.pub | Clip

# 在Git Bash中
cat ~/.ssh/id_ed25519.pub | clip
```
4. 登录GitHub，进入"Settings > SSH and GPG keys"
5. 点击"New SSH key"，粘贴公钥并保存
6. 测试SSH连接：
```bash
ssh -T git@github.com
```
如果看到成功消息，说明配置正确。

## 九、日常工作流建议

1. 每天开始工作前，先拉取最新代码：
```bash
git pull
```
2. 完成一个功能或修复后，提交并推送：
```bash
git add .
git commit -m "描述你的更改"
git push
```
3. 开发新功能时，创建分支：
```bash
git checkout -b 功能分支名
```
4. 功能完成后，合并到主分支：
```bash
git checkout main
git merge 功能分支名
git push
```
5. 定期清理不需要的分支：
```bash
git branch -d 功能分支名  # 删除本地分支
git push origin --delete 功能分支名  # 删除远程分支
```

通过以上步骤，你可以成功将Android项目与GitHub绑定，并实现代码同步。如果遇到问题，可以参考Git或GitHub的官方文档。