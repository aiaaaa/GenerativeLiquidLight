# Generative Liquid Light
___________________________________________
Generative Liquid Light is an homage to the classic 1960s American art form known as the **liquid lightshow**. The project explores how analog liquid projection can be shaped through robotic actuation, gantries, motors, and programmed motion.

The goal is to develop increasingly complex ways of generating liquid light patterns using mechanical control while preserving the organic, fluid behavior that makes the medium so compelling.

See setup photos and recorded work on YouTube:  
https://www.youtube.com/@lubetubeliquidlightshow/playlists

![OverViewRev1](https://user-images.githubusercontent.com/38403966/204412970-02223ea1-54f3-4933-b9f7-65615b919093.jpg)



________

## Hardware

More on the hardware project:  
https://github.com/aiaaaa/lubetube

This project includes an open-source hardware component for controlling liquid lenses. The current system uses relays, gantries, and a pulley-like mechanism to control the distance between two sliding glass surfaces.

The motion system is related in spirit to a swash plate mechanism, using controlled pulls to deform and manipulate the liquid layer between the plates.

Future development includes improved engineering drawings, 3D printable parts, schematics, and a transition from linear actuators to stepper motors. The stepper motor setup is intended to create smoother, more fluid motion, prioritizing expressive movement over the torque stability of screw-based actuators.

---

## What is a Liquid Lightshow?

A traditional liquid lightshow usually includes:

- A flat light source, historically an overhead projector
- Two concave glass plates, often grandfather clock glass
- Two immiscible dyed liquids, typically one aqueous and one oil-based
- A way to project or record the liquid patterns created between the glass layers

Liquid lightshows were often performed live at concerts, especially in mid-century psychedelic and experimental music scenes. Multiple overhead projectors, water, oil, dyes, and art materials allowed performers — and sometimes audience members — to directly shape the visual environment.

Generative Liquid Light builds on this tradition by bringing robotic motion and digital control into the analog process.

---

## Materials and Process

This project uses acrylic paint, oil paint, water, and mineral oil. The liquids do not mix, which is the point. Their separation creates layered aqueous and oleaginous patterns that shift, stretch, and compress as the glass surfaces move.

Mineral oil helps preserve the oil paint layer and keeps it from drying. While this ruins the paint for traditional painting, it works well for this liquid projection process by keeping the material fluid over time.

The result is a hybrid between analog projection, robotic choreography, and generative visual art.

A few useful terms:

**Aqueous**  
A solution where water is the solvent.

**Aliphatic**  
A class of carbon-based compounds, including many oils and hydrocarbons. In this project, it refers mainly to the oil-based liquid layer.

**Oleaginous**  
Oily or greasy in texture. In this context, it describes the viscous, oil-based visual quality of the work.

https://user-images.githubusercontent.com/38403966/204412633-4971cac1-b3f1-4820-83c8-05f562e10f58.mov

---

## Builds

### Rev1

The first revision uses three servo motors to pull the top glass surface up and down. This creates changing pressure and distance between the glass layers, generating liquid motion and projected patterns.

![OverViewRev1](https://user-images.githubusercontent.com/38403966/204412970-02223ea1-54f3-4933-b9f7-65615b919093.jpg)

### Rev2

The next revision will use stepper motors for smoother and more precise control. This should allow for more fluid motion, better repeatability, and more expressive programmed movement.
