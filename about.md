---
layout: about
title: About
---

<!-- al -->
<!-- Random image from Zach Stoebner-->
<div id="random-image"></div>

<script>

// **when adding new images, run rename_images.py and paste output here**
var images = ['1.jpg', '2.jpg', '3.jpg', '4.jpg', '5.jpg', '6.jpg'];  

// Function to select and display a random image
function displayRandomImage() {
    var randomImage = images[Math.floor(Math.random() * images.length)];
    var imgElement = `<img src="assets/images/profiles/${randomImage}" alt="random image of Keith Poletti" style="height:500px;max-width:100%;" >`;
    document.getElementById("random-image").innerHTML = imgElement;
}

// Call the function to display the random image
displayRandomImage();
</script>

## About Me

:wave: Hi, I'm Keith Poletti, a Research Software Engineer at the [Institute of Science and Technology Austria (ISTA)](https://www.ist.ac.at/en/home/). My day-to-day involves building scientific code for research problems and improving the quality of computing services for ISTA researchers. I earned my Master's in Computational Science, Engineering, and Mathematics at UT Austin, advised by [Dr. Stella S. R. Offner](https://sites.google.com/view/stellaoffner/home) and [Dr. Rachel A. Ward](https://rachelward.site/). 

Before my Master's, I studied Aerospace Engineering and Astrophysics at the University of Colorado Boulder. I researched [image tracking software](https://github.com/KPoletti/GaN-NanoWire-Image-Tracking-) for GaN nanowires with [Dr. Charles Rogers](https://spot.colorado.edu/~rogersct/index.html) and [Dr. Daniel Dessau](https://dessau.appspot.com/). Later as part of Dr. Robert Marshall's [LAIR Lab](https://ccar.colorado.edu/lair/index.html), I designed, tested, and manufactuered a very low frequency analog circuit board for the [CANVAS CubeSat](https://ccar.colorado.edu/lair/canvas.html).

My Links
- [GitHub](https://github.com/KPoletti/)
- [LinkedIn](https://www.linkedin.com/in/keith-poletti/)

#### Personal

I live in Vienna and enjoy running (on both roads and trails), crocheting, and film photography in my free time. My current life project is to learn German, but non-coding langauges were never my strength. When not doing one of those things, I am probably listening to an album or watching a movie. 

#### Side Quests

- [Album per Day 2024](/sideQuests/album)
- [Running Training](https://blue-tarsier-068.notion.site/Best-Little-Marathon-Plan-in-Texas-bd873a0100cc4dbc8e8aab4ef1a37f60)
- [Film Photography](/sideQuests/film)
- [German Progress](/sideQuests/deutsch)
