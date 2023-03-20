<pre>
d = document;
ielem = d.getElementsByTagName('iframe')[0];
if(ielem != null){
  d = ielem.contentDocument;
  ielem = d.getElementsByTagName('iframe')[0];
  if(ielem != null){
    d = ielem.contentDocument;
  }
}

elems = d.evaluate(prompt("Xpath", ""),d,null,XPathResult.ORDERED_NODE_SNAPSHOT_TYPE,null);

if(elems.snapshotLength==0)
  alert("（エラー）指定の要素がありません。");
else if(elems.snapshotLength>1)
  alert("（エラー）指定の要素が複数あります。\n黄色（hiddenは表示して青色）にします。");
else
  alert("（正常）指定の要素が見つかりました。\n黄色（hiddenは表示して青色）にします。");

for (i = 0; i < elems.snapshotLength; i++){
  elem=elems.snapshotItem(i);
  if(elem.type=='hidden'){
    elem.type='text';
    elem.style.backgroundColor='blue';
  }else{
    elem.style.backgroundColor='yellow';
  }
}
</pre>