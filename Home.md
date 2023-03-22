<pre>
d = document;
setDoc=()=>{ielem = d.getElementsByTagName('iframe')[0];if(ielem != null){d = ielem.contentDocument;setDoc();}}
setDoc();
</pre>