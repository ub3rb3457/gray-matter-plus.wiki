### **Commit Comment Styles**
[Gitmoji](https://gitmoji.dev/) is a great resource for assigning meaning to emojis for use as a labeling system.
These should be at the start of every commit, corresponding to the nature of the contribution.  
For a new feature:
* ✨ (```:sparkles:```) NEW: 
For an improvement on an existing feature:
* ⚡ (```:zap:```) IMPROVE: 
For a BugFix:
* 🐛 (```:bug:```)FIX:
For Documentation related commits: 
* 📝 (```:memo:```)DOC: 
For signaling a new Release:
* 🚀 (```:rocket:```)RELEASE:
For updates related to testing:
* ✅ (```:white_check_mark:```)TEST:
For updates that introduce breaking changes to the api:
* 💥 (```:boom:```)BREAKING: 

#### ***VSCode Extension*** 
I modified an existing plugin to use the gitmoji schema
```bash
// first clone the repo and navigate to it's root
git clone https://github.com/graymatterf0rge/Gitmoji-Log-VSCode.git
cd Gitmoji-Log-VSCode
// install the vsix compiler and create the package file
npm i -g vcse
vsce package
```
In VSCode, in the *Extensions* view, clicking the "3 dots" menu will allow you to install the extension<br>
![image](https://user-images.githubusercontent.com/31402226/160168611-0eff50de-574b-4753-8bb4-cb2e4d4c1939.png)
