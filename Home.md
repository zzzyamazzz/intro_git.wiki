<pre>
// Web Speech APIのインスタンスを作成
const recognition = new webkitSpeechRecognition();

recognition.lang = "ja";

// 認識された音声をテキストボックスに入力する
recognition.addEventListener('result', (event) => {
const transcript = event.results[0][0].transcript;
document.activeElement.value = transcript;
});

  // 音声認識を開始
const recStrLisn = () => {recognition.start();}
document.body.addEventListener('click', recStrLisn);


document.body.removeEventListener('click', recStrLisn);
</pre>