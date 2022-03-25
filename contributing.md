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
In VSCode, in the *Extensions* view<br>  
![image](https://user-images.githubusercontent.com/31402226/160168916-2b6afd08-6a26-41a9-b9c0-87569102a272.png)<br>
click the "3 dots" menu<br>
![image](https://user-images.githubusercontent.com/31402226/160169332-89cbca94-802c-410c-bb6c-2ceaf3a4ca36.png)<br>
and install the extension<br>
![image](https://user-images.githubusercontent.com/31402226/160169405-df5c0c26-2a3b-4892-b25b-406ddcafafd4.png)<br>

