pseudo code

function draw objects
    asteroid, (width)random, (height)random, (colour) image?
    Ship, width, height, image or shape
    tie, width, height, image or shape

function movements
    asteroid and ties  (
       asteroidYpos = asteroidYpos + asteroidSpeed
       asteroidXpos = random starting position
       )

    ship   (
       shipYpos = setnumber
       shipXpos = shipXpos + shipspeed
       
      when 'A' pressed increase shipspeed
      when 'D' pressed decrease and minus shipspeed

     laser  (
         when 'W' pressed, draw laser at shipXpos, laserYpos = laserYpos + laserspeed

