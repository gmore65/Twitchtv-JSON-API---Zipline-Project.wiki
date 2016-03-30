Welcome to the Twitchtv-JSON-API---Zipline-Project wiki!

Addons to put on codepen:
CodePen.io overrides the Window.open() function, 
so if you want to open windows using jQuery, you will 
need to target invisible anchor elements like this one: 
<a target='_blank'>.

HTML
<html>

<head>
  <link href='https://fonts.googleapis.com/css?family=Nova+Square' rel='stylesheet' type='text/css'>
</head>

<body class="container center">
  
    <h1 class="nova">Twitch App</h1>
    <div class="row">
      <div class="col-xs-4">
        <div><button>online</button></div>
        <div><button>offline</button></div></div>
    <ul class="list-group left col-xs-4" id="list">
      <li class="list-group-item">user1<span class="right" >online</span></li>
      <li class="list-group-item">user2</li>
  </ul>
      
      
  </div>
  
<footer>Created G.S</footer>
  </body>

</html>


CSS
html{
  background-color: black;
}

.right{
  text-align: right;
  background-position: right, center;
}
.center{
  text-align: center;
}
.left{
  text-align: left;
}
.nova {
  color: white;
  font-family: 'Nova Square', cursive;
  font-size: 400%;
text-shadow: 5px 5px 5px #9900ff, 0 0 5px #9900ff;}


JS/JQUERY

//endpoint https://api.twitch.tv/kraken
//loads script when the page is ready
$( document ).ready(function() {
  var channels = ["freecodecamp", "storbeck", "terakilobyte","habathcx","RobotCaleb","thomasballinger","noobs2ninjas","beohoff"];
  console.log(channels.length);
  console.log(channels[1])
  $('#list').append('<li>user3</li>');
  $('li').each(function() {
               $(this).addClass('list-group-item');
               });
  for (var i = 0; i < channels.length; i++)
  $.getJSON('https://api.twitch.tv/kraken/streams/freecodecamp?callback?', function(data){
         var userLogo = data.stream.channel.logo; 
    console.log(userLogo);
    console.log(data);});
  $.getJSON('https://api.twitch.tv/kraken/streams/Valkrin?callback?', function(data){
                             var userStatus = data.stream;   
    console.log(data);
    console.log(userStatus);});
});
