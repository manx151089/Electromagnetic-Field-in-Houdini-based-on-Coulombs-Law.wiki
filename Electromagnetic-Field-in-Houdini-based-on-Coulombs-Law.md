Lets start with creating a grid and scattering some points on them plugging it into the first input of the point wrangle. After that in the next two inputs of the point wrangle plug in a couple of add nodes.

![](https://github.com/manx151089/Electromagnetic-Field-in-Houdini-based-on-Coulombs-Law/blob/master/img/coulombsLawVex_01.gif)

The vex code in the point wrangle is based my rough interpretation of Coloumb's Law as i read it on its wikipedia page.

https://en.wikipedia.org/wiki/Coulomb's_law

You can directly copy paste the vex code from the below link.
https://github.com/manx151089/Electromagnetic-Field-in-Houdini-based-on-Coulombs-Law/blob/master/coulombsLaw_pointwrangle.cpp

``float ke`` is a Coloumb's constant which i lowered the exponent from ``exp(10,9)`` to ``exp(10,1)`` of according to my scene scale and also to avoid hit infinity. Also I normalized this in later lines so it doesn't really matter but I kept the component maybe if I could use it the next time I hit base with this.

Also, toggle on the point0 checkbox in the add nodes. 

In the next few lines we define ``float q1,q2`` with the points we created with the two add nodes.

The main gig happens in ``vector f=ke*(q1*q2)/(r*r)`` that's the expression derived by Coulomb himself! 

Put a copy to points node and add a geometry you want to instance on those points.

![](https://github.com/manx151089/Electromagnetic-Field-in-Houdini-based-on-Coulombs-Law/blob/master/img/coulombsLawVex_02.gif)

After that use a transform node to move both the add points to different locations and play around with this as much as you like.

![](https://github.com/manx151089/Electromagnetic-Field-in-Houdini-based-on-Coulombs-Law/blob/master/img/coulombsLawVex.gif)

Please like this if page if your'e on git and dont forget to pay your respects to Coulomb. If you look at him in the picture below he looks like an overdressed FX TD in a projects wrap party! 😃 

![](https://github.com/manx151089/Electromagnetic-Field-in-Houdini-based-on-Coulombs-Law/blob/master/img/Coulomb.jpg)
