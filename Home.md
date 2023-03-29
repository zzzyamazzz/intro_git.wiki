<pre>
javascript:(()=>{const recognition=new webkitSpeechRecognition();recognition.lang="ja";recognition.addEventListener('result',(event)=>{const transcript=event.results[0][0].transcript;document.activeElement.value=transcript});const recStrLisn=()=>{recognition.start()};document.body.addEventListener('click',recStrLisn)})()


javascript:(()=>{document.body.removeEventListener('click', recStrLisn);})()

</pre>