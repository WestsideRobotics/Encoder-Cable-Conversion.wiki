# Encoder Cable Conversion

<i>1/23/2023 preliminary draft</i>

<!-- 
This text does not appear at the published wiki.
-->

## Introduction

**<i>Urgent!</i>**  You need an **encoder cable** for a **NeveRest** DC motor.

This article shows an **emergency conversion of a TorqueNADO encoder cable into a NeveRest encoder cable**.

Why?  Your existing cable has been bent or pulled out by its wires, too many times.  But you have no extras, of that type.

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/020-encoder-trouble-20.png]]</p>

Or, you are switching from a **Tetrix TorqueNADO** motor to a **NeveRest** motor (perhaps to change gear ratio).  But your NeveRest motors have no encoder cables.

Certainly you should immediately order a new cable from AndyMark.

- Order the [**am-2992**](https://www.andymark.com/products/hall-effect-encoder-cable-with-4-pin-connector) (left image) if using the [**REV level shifter**](https://www.revrobotics.com/rev-31-1389/).

- Or use the [**am-2926a**](https://www.andymark.com/products/encoder-cable-for-neverest-motor-to-rev-expansion-hub-version-a) (right image) to connect directly to a REV Control Hub or Expansion Hub, without a REV level shifter.

**Both choices work.**

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/025-Andymark-cables.png]]</p>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki#encoder-cable-conversion]]</i><p>

## Encoder Cable Differences

Need something **right now**?  If you have an encoder cable for the Tetrix TorqueNADO, you're in luck!  Here you'll make an **emergency conversion of a TorqueNADO encoder cable into a NeveRest encoder cable**.

This scenario is common.  From the FIRST Storefront, many new teams received a Tetrix FTC Competition Set including four TorqueNADO 60:1 motors.  Their encoder cables have two parts: a long cable with 2 grey wires (of 4), and a short adapter cable.

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/030-motors-arrows.png]]</p>

Perhaps you already tried to use the TorqueNADO cable for your NeveRest motor.  The connectors do fit, but... NOPE!  There's no signal from the encoder.

You may have also tried to use the REV level shifter with its REV sensor cable.  Same result.

Why no signal?   Examine the pin arrangement, or **pinout**, of each motor:

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/050-pinouts-50.png]]</p>

You can see the **middle two encoder pins are reversed**.  This is true for all TorqueNADO motors (left image above) and all NeveRest motors (right image above).

So, you want to swap two wires in the TorqueNADO cable.  Here you'll do this at the rectangular black connector end (easier than the white connector end).

Should you swap the middle two wires at that black connector end?

**NO!**  Watch out for the red wire, which crosses under (see below).  Now the "middle two wires" (green arrows below) are **not** in the middle -- they are the **top two wires** (blue arrows below).

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/070-middle-2-wires.png]]</p>

Now we see: the task is to **swap the top two wires**. Let's dive in.

Separate the black wire from both grey wires on either side, for about 1 inch below the connector.

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/080-loosen-wires.png]]</p>

This gives some slack wire for the next steps.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki#encoder-cable-conversion]]</i><p>

## Remove Black Wire

You need one very advanced tool, a **push-pin**.  If you're in a classroom, just borrow one from the bulletin board.

Insert the tip of the pin between the raised metal lip of the second wire's terminal and the edge of the black plastic flap.  If needed to create a gap, temporarily push the black wire **into** the connector.

Gently press the pin to lift the plastic flap slightly.  Don't lift it high, or it may snap -- bad news!

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/090-lift-clip-black-20.png]]</p>

Gently pull on the black wire.  This is easier with a third hand -- ask another student for help.  

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/100-pull-out-black-20.png]]</p>

The wire will begin to slide out, when the plastic flap is no longer capturing the swaged metal terminal.  At this point you can remove the push-pin.

Remove the black wire completely.

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/110_remove-black-20.png]]</p>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki#encoder-cable-conversion]]</i><p>

## Remove Grey Wire

Now repeat these steps for the grey wire at the outer/top edge.

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/120-lift-clip-grey-20.png]]</p>

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/130-pull-out-grey-20.png]]</p>

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/140-press-down-clips-20.png]]</p>

If the plastic flaps are deformed upwards, press them down to be flat again.

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki#encoder-cable-conversion]]</i><p>

## Insert Grey Wire

Orient the grey wire with the raised section of the terminal facing **upwards**.  This will be captured by the plastic flap, pressed down.

Insert the grey terminal into the second slot.

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/150-insert-grey-20.png]]</p>

Push it all the way in, and press down again on the plastic flap as needed to capture the terminal.

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/160-grey-installed-20.png]]</p>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki#encoder-cable-conversion]]</i><p>

## Insert Black Wire

Repeat these steps for the black wire, in the outer/top slot.

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/170-insert-black-20.png]]</p>

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/180-black-installed-20.png]]</p>

**<i>Congratulations!</i>**  You have created an emergency NeveRest encoder cable.

<i>Save that push-pin, it can fix loose XT30 power connectors on your REV Control Hub and Expansion Hub.  But that's another story...</i>

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki#encoder-cable-conversion]]</i><p>

## Label and Use Cable

Label this cable as "NeveRest Only" or "NR ONLY", so it's never used for TorqueNADO.

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/190-wire-labeled-20.png]]</p>

<i>This process is reversible, if done carefully -- but not many times!</i>

This black connector then plugs in (as before) to the same short adapter cable that came with the TorqueNADO motor.

Line up **only the red wires** to each other.  The other colors won't match.

Shown below, that adapter connects to the REV Hub's encoder port.

<p align="center">[[https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki/images/200-short-adapter.png]]</p>

Your emergency cable could also be used with the **REV level shifter**, if desired.  Essentially, this cable is now the equivalent of the AndyMark [**am-2992**](https://www.andymark.com/products/hall-effect-encoder-cable-with-4-pin-connector) -- with 'incorrect' colors.

<i>Yes, the short TorqueNADO adapter cable is 'wire-equivalent' to the REV level shifter with its REV sensor cable.  The TorqueNADO adapter powers the encoder at the REV Hub's native **3.3V**, while the REV level shifter provides **5V** to the encoder.   Again, both work.</i>

In either case, you can now use this emergency NeveRest encoder cable until your AndyMark order arrives.  Good luck this season!

<p align="right"><i>[[Return to Top|https://github.com/WestsideRobotics/Encoder-Cable-Conversion/wiki#encoder-cable-conversion]]</i><p>

================

<i>Questions, comments and corrections to westsiderobotics@verizon.net</i>

<i>TorqueNADO and NeveRest are trademarks of Pitsco Education, LLC and AndyMark, Inc., respectively.</i>

.
<!-- 
This text does not appear at the published wiki.

This article was inspired by Uni High students who decided to use encoders for driving, but had recently changed robot drive motors from 60:1 TorqueNADO to 40:1 NeveRest.  The NeveRest motors were donated, without the rainbow-colored AndyMark encoder cables.  The team lacked the means or lead time to purchase new encoder cables.

-->
