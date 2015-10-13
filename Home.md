# Welcome to the sampleApp wiki!

## draft 1
What: listing videos according to some criteria: live events ; most popular ; most recent ; etc. 

The list of videos is displayed with their thumbnails and title. Each time the user clicks a thumbnail, a new video player is loaded over the thubmnail. 

=> not the best thing to do in terms of performance, because you might end up with a lot a video playing concurrently (might be painful for the browser performances, to the user bandwidth, etc.). 

=> what to do next? load every new video in a single player instance 

## draft 2 
What: a single player on the page. 

Videos are listed as before, but when you click on a thumbnail the video plays on the unique player.  