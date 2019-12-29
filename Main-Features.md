## This page should help you with how you can change/add main features:
 The Following image shows which section the main features regards:

![](https://i.imgur.com/R2kPfAY.png)


### How to Change/Add/Remove:
#### Main Features Title:

Inside the main `index.html` file you can notice both notes. "-- Main Features Title --" and "-- Main Features --".
On the MainFeaturesTitle you can change the tile and the little text below it.

By default:

<section class="py-5" style="margin-top: 1rem;">
  <div class="container">
    <h4 class="display-4">Why the GrassBlock?</h4>
    <p class="lead">The best server ever! Lightweight is the way!</p>
  </div>
</section>

---

#### Main Features:

By default, there're 3 main features on the Template, but you can add/remove/edit the current ones inside the `index.html`.

<div class="feature-box col-lg-4 green">
  <i class="fas fa-memory fa-4x" style="margin-top: 5%;"></i>
  <h3 class="textblack">Faster than Flash</h3>
  <p class="descbox textgray">
  We are hosted with a great hosting! Our package is the best one so you won't 
  experience lag or crashes that interrupts the gameplay.
  </p>
</div>

#### Note for the " i " TAG.
If you'd like to change that image icon I would personally suggest you use font-awesome.
You can access https://fontawesome.com, search for an icon, click on it and then click to "use".

An " i " tag will be generated. Just copy it and change on the DIV.
you can put inside the `class=" here "` the class `fa-PX` so the icon size would be different.

E.g.:
`class="fas fa-memory fa-5x"` -> Here I'm using 5x the icon size. On the example above, 4x the icon size, and so on.

---

#### Remove Main Features Completely

If you're looking to completely remove the Main Feature section, just remove both " section " tags from the HTML file.
Remove from the `<section>` where the section starts to the `</section>` where the section ends.