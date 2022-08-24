# Windows安装
## NodeJs
## 先安装NodeJS [NodeJs教程](https://www.runoob.com/nodejs/nodejs-tutorial.html)
### 使用path命令，在CMD中查看NodeJs的路径是否添加
### 使用node --verion，npm -v命令查看node和npm是否安装成功
## 安装TypeScript
### 运行npm install -g typescript
### 添加系统路径：C:\Users\{Your_User_Name}\AppData\Roaming\npm
### 运行tsc -v查看typeScript是否安装成功

## npm报错 unable to get local issuer certificate
### npm config set strict-[ssl] false
## npm镜像
### 还原镜像 npm config set registry https://registry.npmjs.org
### 淘宝镜像 npm config set registry https://registry.npm.taobao.org
### 查看镜像 npm config get registry
## VS Code 
### cannot be loaded because running scripts is disabled on this system
### Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser

