---
description: List all saved bookmarks with their summaries.
allowed-tools: ["Bash"]
---

Run this Bash command and show its full output:

```bash
node -e "
const fs=require('fs'),os=require('os'),path=require('path');
const dir=path.join(os.homedir(),'.claude','bookmarks');
if(!fs.existsSync(dir)){console.log('no bookmarks yet. save one with /bookmark-save <name>');process.exit(0);}
const files=fs.readdirSync(dir).filter(f=>f.endsWith('.json')).sort();
if(files.length===0){console.log('no bookmarks yet. save one with /bookmark-save <name>');process.exit(0);}
console.log('=== Bookmarks ===');
for(const f of files){
  try{
    const b=JSON.parse(fs.readFileSync(path.join(dir,f),'utf8'));
    const branch=b.git?.branch||'-';
    const note=b.note?' — '+b.note:'';
    console.log(b.name.padEnd(28)+'  '+(b.created_at||'').slice(0,16).padEnd(18)+branch.padEnd(20)+note);
  }catch{console.log(f+'  (corrupt)');}
}
console.log('');
console.log('load with /bookmark-load <name>');
"
```

Stop after the output.
