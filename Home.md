<pre>
javascript:(function(){
  var submitButtons = document.querySelectorAll('input[type="submit"], button[type="submit"]');
  for(var i = 0; i < submitButtons.length; i++) {
    var button = submitButtons[i];
    button.addEventListener('click', function(event) {
      event.preventDefault();
      var form = this.closest('form');
      var formData = new FormData(form);
      console.log('Form data:', formData);
    });
  }
})();
</pre>