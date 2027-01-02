# PixAI 一括貼り付けブックマークレット

組み立てタブの「まとめてコピー」（PixAI）の内容を、PixAI の生成ページで1回貼るだけでプロンプト欄とネガティブ欄に振り分けます。「生成」は押しません。

## 使い方

1. Safari で適当なページをブックマークに追加する（名前は「PixAI一括貼り付け」など）。
2. ブックマーク一覧で長押し →「編集」→ URL 欄を消して、下のコード（`javascript:` から始まる1行）を貼り付ける。
3. アプリの出力先を PixAI にして、「まとめてコピー」または「コピーしてPixAIを開く」を押す。
4. PixAI の生成ページ（`https://pixai.art/generator/image`）で使うモデルを選び、ブックマーク一覧からこのブックマークを押す。出てきた欄に貼り付けて「反映する」を押す。

Safari で開いたページだけで使えます。PixAI アプリの中では使えません。

## 貼り付ける形式

`【プロンプト】` `【ネガティブ】` の見出しで区切ります。見出しがない欄は変更しません。見出しだけの欄は空にします。以前の形式（`## プロンプト` `## ネガティブ`）も使えます。見出しがまったくないときは、確認してから全文をプロンプト欄に入れます。

## 一括貼り付け

```text
javascript:(()=>{let old=document.getElementById('pixai-paste-box');if(old)old.remove();let E=(t,s,x)=>{let e=document.createElement(t);e.style.cssText=s;if(x)e.textContent=x;return e};let box=E('div','position:fixed;inset:0;z-index:2147483647;background:rgba(10,10,25,0.94);padding:16px;box-sizing:border-box;color:rgb(255,255,255);font-family:sans-serif;overflow:auto;pointer-events:auto');box.id='pixai-paste-box';let note=E('div','font-size:13px;line-height:1.6;margin-bottom:10px','【プロンプト】【ネガティブ】の見出し付きで1回貼ってください。いまの内容は上書きします。見出しがない欄は変えません。');let ta=E('textarea','width:100%;height:42vh;font-size:16px;box-sizing:border-box;border-radius:8px;padding:10px;background:rgb(255,255,255);color:rgb(20,20,40)');ta.placeholder='【プロンプト】\n...\n【ネガティブ】\n...';let bs='flex:1;font-size:17px;padding:14px;border-radius:8px;';let row=E('div','display:flex;gap:12px;margin-top:14px');let apply=E('button',bs+'border:0;background:rgb(245,243,194);color:rgb(20,20,40);font-weight:700','反映する');let cancel=E('button',bs+'border:1px solid rgb(180,180,200);background:transparent;color:rgb(255,255,255)','キャンセル');let clr=E('button','width:100%;margin-top:12px;font-size:15px;padding:12px;border-radius:8px;border:1px solid rgb(180,180,200);background:transparent;color:rgb(255,255,255)','プロンプト欄を空にする');row.append(apply,cancel);box.append(E('div','font-size:18px;font-weight:700;margin:10px 0','PixAI にまとめて貼り付け'),note,ta,row,clr);for(let n of ['focusin','focusout','pointerdown','mousedown','touchstart','keydown'])box.addEventListener(n,e=>e.stopPropagation());document.body.append(box);ta.focus();let wait=ms=>new Promise(r=>setTimeout(r,ms));let vis=x=>!!(x&&x.getClientRects().length);let name=x=>((x.innerText||x.getAttribute('aria-label')||'')).trim();let flat=s=>s.replace(/\s+/g,'');let all=s=>[...document.querySelectorAll(s)].filter(x=>!box.contains(x));let isNeg=x=>{let l=x.id?document.querySelector('label[for="'+CSS.escape(x.id)+'"]'):null;return /negative|ネガティブ/i.test([x.placeholder,x.getAttribute('aria-label'),l&&l.textContent].join(' '))};let getNeg=()=>all('textarea').filter(isNeg)[0];let getMain=()=>all('div.ProseMirror[contenteditable]').filter(vis)[0]||all('textarea').filter(x=>vis(x)&&!isNeg(x))[0];let val=x=>x.tagName=='TEXTAREA'?x.value:x.innerText;let fill=async(x,text)=>{if(x.tagName=='TEXTAREA'){Object.getOwnPropertyDescriptor(HTMLTextAreaElement.prototype,'value').set.call(x,text);x.dispatchEvent(new Event('input',{bubbles:true}));x.dispatchEvent(new Event('change',{bubbles:true}))}else if(x.editor&&x.editor.commands&&x.editor.commands.setContent){x.editor.commands.setContent({type:'doc',content:text.split('\n').map(t=>t?{type:'paragraph',content:[{type:'text',text:t}]}:{type:'paragraph'})},true)}await wait(250);if(flat(val(x))!=flat(text)){x.focus();await wait(80);if(x.select)x.select();else document.execCommand('selectAll');document.execCommand('delete');if(text)document.execCommand('insertText',false,text);await wait(250)}return flat(val(x))==flat(text)};let openNeg=async()=>{let set=()=>all('button[data-chip="settings"]').filter(vis)[0]||all('[role=tab]').filter(x=>vis(x)&&/^(設定|Settings)$/.test(name(x)))[0];let adv=()=>all('button').filter(x=>vis(x)&&/^(詳細設定|Advanced)$/.test(name(x)))[0];let shut=null;if(!getNeg()&&!adv()){let s=set();if(s){s.click();await wait(900);if(s.dataset.chip)shut=()=>{let t=all('button').filter(x=>vis(x)&&/^(Close|閉じる)$/.test(name(x))).pop();if(t)t.click()}}}if(!getNeg()){let a=adv();if(a&&a.getAttribute('aria-expanded')!='true'){a.click();await wait(700)}}return shut};cancel.onclick=()=>box.remove();clr.onclick=async()=>{let e=getMain();let ok=e&&await fill(e,'');box.remove();alert(ok?'プロンプト欄を空にしました':'プロンプト欄を空にできませんでした')};apply.onclick=async()=>{let src=ta.value.replace(/\r/g,'');if(!src.trim()){alert('何も貼り付けられていません。欄を長押しして「ペースト」してください');return}if(/【(ベース|キャラ\d+)|^\x23\x23 *(ベース|除外|キャラ\d)/m.test(src)){alert('NovelAI 用の内容です。アプリの出力先を PixAI にして、コピーし直してください');return}let parts={},last=null,m,re=/【(プロンプト|ネガティブ)】|^\x23\x23 *(プロンプト|ネガティブ) *$/gm;while((m=re.exec(src))){if(last)parts[last.k]=src.slice(last.e,m.index).trim();last={k:m[1]||m[2],e:re.lastIndex}}if(last)parts[last.k]=src.slice(last.e).trim();if(!last){if(!confirm('見出しがありません。貼り付けた文章を全部プロンプト欄に入れますか？\n\n'+src.trim().slice(0,80)))return;parts['プロンプト']=src.trim()}apply.disabled=true;apply.textContent='反映中…';let warn=[];try{if('プロンプト' in parts){let e=getMain();if(!e)warn.push('プロンプト欄が見つかりません');else if(!await fill(e,parts['プロンプト']))warn.push('プロンプトを正しく入れられませんでした。欄を確認してください')}if('ネガティブ' in parts){let shut=await openNeg();let e=getNeg();if(!e)warn.push('ネガティブ欄が見つからないため未反映です（Flash など欄のないモデルや、クラシック画面では使えません）');else if(!await fill(e,parts['ネガティブ']))warn.push('ネガティブを正しく入れられませんでした。欄を確認してください');if(shut)shut()}}catch(x){warn.push('途中で止まりました：'+x.message)}box.remove();alert(warn.length?'確認してください。\n'+warn.join('\n'):'反映しました')};})()
```

前の内容は上書きされるので、先に消す必要はありません。プロンプトだけ消したいときは、同じ画面の「プロンプト欄を空にする」を押します（ネガティブ欄は変わりません）。

## 気をつけること

- **ネガティブ欄のないモデルがあります。** Tsubaki 3.5 Flash・Tsubaki.3 Flash はネガティブに対応していません（PixAI の公式資料による）。Tsubaki.2 は Pro・Ultimate モードのときだけ使えます。その場合はプロンプトだけ反映し、ネガティブが未反映だと知らせます。
- **ネガティブ欄には、モデルごとの既定の文が最初から入っています。** 反映すると、アプリのネガティブに置き換わります。アプリのネガティブが空のときは `【ネガティブ】` の見出しを出さないので、PixAI 側の内容がそのまま残ります（前に反映したネガティブも残ります）。
- **「プロンプト自動変換」がオンだと、PixAI がプロンプトを書き換えます。** 入れたとおりに使いたいときは、PixAI の「設定」でオフにしてください。
- プロンプトの文字数の上限はモデルによって違います（PixAI の API 資料では Tsubaki.2・Tsubaki.3 が10,000文字、ほかは4,096文字）。

## 保守メモ

- 2027-01-02 に PixAI の実際のページ（未ログイン、Chromium）で確認。スマホ表示は Haruka v2・Tsubaki 3.5・Tsubaki.3 でプロンプトとネガティブ、Tsubaki 3.5 Flash・Tsubaki.2（初期のモード）でプロンプトのみ。PC表示は Haruka v2。iPhone の Safari と、ログインした状態では未確認。
- 従来の画面（クラシック生成パネル）では、プロンプトだけ反映できることを確認。ネガティブ欄は見つけられず、未反映と表示される。
- プロンプト欄は新しい画面では `.ProseMirror`（tiptap。要素の `editor` から操作できる）、従来の画面ではモデルによって `textarea`。
- ネガティブ欄は「設定」→「詳細設定」を開くまでページ上に存在しない。スマホ表示の「設定」は `data-chip="settings"`、PC表示はタブ。ネガティブ欄はラベルか placeholder の「ネガティブ／Negative」で探す。
- PixAI の画面が変わると動かなくなることがある。コードに `#` や `%20` のような文字を入れない（URL として途中で切れたり変換されたりするため）。
- `https://pixai.art/generator/image` は、PixAI の設定（apple-app-site-association）でアプリ起動の対象から外れているため、iPhone でも Safari で開く。
