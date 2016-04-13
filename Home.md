Welcome to the Twitchtv-JSON-API---Zipline-Project wiki!

Addons to put on codepen:
CodePen.io overrides the Window.open() function, 
so if you want to open windows using jQuery, you will 
need to target invisible anchor elements like this one: 
<a target='_blank'>.

**HTML**

<html>

<head>
  <link href='https://fonts.googleapis.com/css?family=Nova+Square' rel='stylesheet' type='text/css'>
</head>
  
<body class="container center">
  
    <h1 class="nova">Twitch App</h1>
    <div class="row">
      <div class="col-xs-4" id="buttonUser">
        <div><button id="online"><div class="icons">&#9679 </div> online</button></div>
        <div><button id="offline"><div class="icons red">&#9679 </div>offline</button></div>
        <div><button id="all"><div class="icons green">&#9679 </div>All users</button></div>
      </div>
    <ul class="list-group left col-xs-4" id="list">
      
  
  </ul>
  </div>

  
<footer>Created G.S</footer>
  </body>

</html>

**CSS**


* {
  margin: 0;
  padding: 0;
}

html {
  background: url(http://previews.123rf.com/images/nightblossom66/nightblossom661403/nightblossom66140300001/26903984-Vector-background-with-a-video-game-theme-NOT-a-pattern-Stock-Vector.jpg);
}

body {
  background-color: #66ff00;
}

li {
  overflow: auto;
}

li img {
  float: left;
  width: 50px;
  height: auto;
  margin: 0 10px 0px 0;
}

.right {
  text-align: right;
  background-position: right, center;
}

.center {
  text-align: center;
}

.left {
  text-align: left;
}

.nova {
  color: white;
  font-family: 'Nova Square', cursive;
  font-size: 400%;
  text-shadow: 5px 5px 5px #9900ff, 0 0 5px #9900ff;
}

.noStream {
  background-color: #ccffff;
}

button {
  width: 12px;
  text-align: left;
  overflow: hidden;
  white-space: nowrap;
}

 #buttonUser {
  text-align: right;
  padding: 0px;
}

.icons {
  display: inline-block;
  text-align: left;
  color: blue;
}

.red {
  color: red;
}

.green {
  color: green
}


**JS/JQUERY**

//endpoint https://api.twitch.tv/kraken
//loads script when the page is ready
$(document).ready(function() {
  var channels = ["freecodecamp", "storbeck", "terakilobyte", "habathcx", "RobotCaleb", "thomasballinger", "noobs2ninjas", "beohoff", "gaminglive_tv1", "ESL_SC2"];
  var status = {};
  var userStatus = {};
  var logo, person, user;
  
  for (var i = 0; i < channels.length; i++) {
    user = channels[i];
    //requestInfo(user);
    listID(user);    
    

  };
  
  //$('li:eq(' + i + ')').append(" status: " + userStatus);
  function allUser(user, userStatus, logo) {
    console.log(userStatus);
    
    $('li').append(userStatus);
    $('#test').text(userStatus);
   
  };

  function listID(user) {
    requestInfo(user);
    $('#list').append('<li><a href="https://www.twitch.tv/' + user + '/profile" target="_blank">' + user + '</a> <br \> status: </li>');
    $('li').eq(i).attr('id', user);
     $('li').each(function() {
      $(this).addClass('list-group-item');
      //console.log(i);

    });
  }
  function requestInfo(user){
   console.log(user);
     $.getJSON('https://api.twitch.tv/kraken/streams/' + user + '?callback?', function(data) {
      status = data.stream;  
      if (status !== null && status !== undefined) {
        userStatus = data.stream.game;
        logo = data.stream.channel.logo;
        $('#'+user+'').append(userStatus);
        $('#'+user+'').prepend('<img src='+logo+'>');
       //allUser(user, userStatus, logo);
       $('#'+user).removeClass('noStream');
      } else {
        userStatus = "null";
        logo = "http://images.clipshrine.com/download/downloadpngsmall/Black-Question-Mark-2269-small.png"
        $('#'+user+'').prepend('<img src='+logo+'>');
        $('#'+user).append(userStatus);
        $('#'+user).addClass('noStream');
        //allUser(user, userStatus, logo);
      };
     console.log(data);
     console.log(userStatus);
      
    })
  };
$('#online').on('click', function(event){
  event.preventDefault();
   $('li').show();
  $('.noStream').hide();
});
  $('#offline').on('click', function(event){
    event.preventDefault();
    $('li').hide();
    $('.noStream').show();
  })
  $('#all').on('click', function(){
    event.preventDefault();
    $('li').show();
  })
  $('button').on('mouseover', function(){
    ids = this.id;
   $(this).stop().animate({
     width: '75px'
     
   });
  });
  $('button').on('mouseout', function(){ 
     $(this).stop().animate({
     width: '12px'
     
   });  //.stop() is used to prevent the animation buildup.
  });
});

