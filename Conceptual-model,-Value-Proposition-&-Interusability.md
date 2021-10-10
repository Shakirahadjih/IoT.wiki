Keywords: Composition, Consistentie, Continuity, Data, User Experience <br>
_If you remember nothing else, remember the 3 Cs of Interusability: Continuity, Composition, and Consistency._

## [Designing for interusability](https://uxdesign.cc/designing-for-interusability-9e22d74bf540) 

![Platform Experience test](https://miro.medium.com/max/2000/1*tYPbdu8WghnOjNaBRjyHOA.png)

Gezamenlijk kunnen drie concepten je platform experience verbeter: continuity, composition, en (gepaste) consistency.

### Continuity
_(n.) The uninterrupted flow of data and interactions within and across tools_

Aandacht van de gebruiker is erg waardevol en makkelijk te verliezen. Als een designer moet je het de gebruiker zo makkelijk mogelijk maken om te blijven focussen op hun taak. Dit betekent dat het platform zo min mogelijk de gebruiker moet blokkeren om hun taak te voldoen.

**✅ Share data and content across tools** <br>
Wanneer je data invoert verwacht de gebruiker dit maar eenmalig te hoeven doen. Pre-load data waar dat kan. Zorg dat ze data altijd bij de hand hebben.

**✅ Prevent notification déjà vu** <br>
Verschillende tools moeten data delen. Dezelfde actie in een andere tool moet gesynchroniseerd zijn.

**✅ Signpost transitions between tools (don’t design dead-ends)** <br>
Track de data rondom je platform. Wat zijn de meest waardevolle exports? Waar gaan gebruikers heen na het gebruiken van jouw platform?

### Composition
_(n.) How functionality is organized and distributed across tools in a system._

✅ **Consolidate functionality** <br>
Vraag je af of een zelfgelijke feature moet bestaan in meerdere tools in hetzelfde systeem. Voor velen gebruikers kan dat onduidelijk zijn. 

✅ **Design platforms to match existing mental models** <br>
When deciding how to distribute functionality across multiple tools in a system, ask your users first! Take into account the context in which each tool will be used (_**workflows**_), and what users expect each to do (_**mental models**_). If the system design more closely matches those mental models, your users will be better able to navigate the system on their own.

### (Appropriate) Consistency
(n.) The extent to which different parts of a system adhere to the same rules

Of these three interusability heuristics, consistency is the most well publicized. In theory, consistency is a no-brainer — of course there should be rules to govern interface designs — without them it would be a mess! In practice, however, it’s tricky to know how strictly components and tools need to adhere to the rules. How do you evaluate if it’s ok to deviate from a standard?
If you’ve worked within or managed a design system, you’ll know that a top-down mandate to comply with the system rules leads to chaos just the same as no rules at all. It’s difficult to police every interface element. If consistency is a tool to help your users learn how to use a new tool, prioritize semantic consistency even over brand consistency.

✅ **Build consistency from the ground up** <br>
Users should be able to transfer their knowledge about the system from one tool to others. If your tools don’t share an information architecture or have fundamentally different data models, consistent primary button styles won’t help your users. Prioritize consistent system-wide patterns like universal navigation, authentication, and search.

✅ **Consistent terminology** <br>
From the IoT chapter we learn:
Where visual elements also convey meaning it is vital that they are used in the same way.
Most people will never notice if you use slightly different geometric sans serif fonts across all your system tools. What will trip them up is if you use a big exclamation point❗for error messages in one tool and for warning messages in another. Or if you have different UI controls to perform the same actions. Consider building guidelines for microcopy and micro-interactions right into your design system.
As per usual, Claire Rowland says it best:
Words, data, and actions that are the same across tools should be understood to be the same.
Words, data, and actions that are different should be understood to be different.

![Interusability](https://miro.medium.com/max/7680/1*dgR4NzdRbwCW5lNqkKi3dw.png)

## [Thingscon: Claire Rowland (Independent UX Designer)](https://vimeo.com/148253897)

### Conceptual model
_How should users think about the system?_

Het gaat om de goede werking van gehele systemen, niet de features individueel.

> Value Proposition; What does it do? -->
Conceptual model; How does it work? -->
Interaction model; How do I use it?

Connectivity is not 100% reliable. Internet connectie kan wegvallen. Denk hier over na. Gebruikers moeten willen begrijpen hoe een product een connectie maakt. Dit kan op twee manieren:
* Help de gebruiker te begrijpen hoe de system models werken.
* Simplify the conceptual model, doe alsof het niet complex is. What the user needs to know.

### Interusability
_Interactions spanning multiple devices with different capabilities. Creating a coherent system UX_

_Consistentie_ <br>
Be true to the device. <br>
Interaction architecture moet niet hetzelfde zijn.

_Continuity_ <br>
Gaat over het handelen van fouten (in netwerk). Design voor een late reactie, cross-devices reageren niet altijd meteen. Zorg dat de gebruiker de werking niet in twijfel trekt:
* **White Lie:** Confirm action, backpedal if something goes wrong.
* **Be transparant:**  <br>
      - Acknowledge action, show that it is in progress; <br>
      - Confirm state change only once it;s done.

Intermittency 

"As you make the user interaction simpler you make things more complicated for the designer or engineer" <br>
Larry Tesler
