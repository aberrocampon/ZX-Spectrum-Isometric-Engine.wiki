Welcome to the ZX-Spectrum-Isometric-Engine wiki!

Annotations at different significant stages of the development:

---

*Commit: 070bed119e6f5b76d46306d3c3ceef8b5902a43f*

Functionality implemented:
* physic engine: simulating gravity, elastic collisions, friction. Based on solid contention boxes.
* Drawing ordering of isometric objects based on only one reference coordinate (center of contention box used by physic engine). This drawing order allows to implement the known painter algorithm in order to represent the objects and hide the furthest objests behind the closest ones.
* Graphic representation of isometric objects based on bitmaps (with 1 bit indexed color only) with masks to represent transparency.
* Graphics bitmaps grouped in a sequence of frames in order to confer animation sequences to the isometric objects.
* Update of the display buffer based on 2 virtual buffers (triple buffering). One of the buffers is invariant in a location or room of the map bacause keeps an invariant background and is used to erase the previously drawn sprites drawn in the second virtual buffer before drawing them again for the next display frame. After a frame is drawn in the virtual buffer the physical display buffer is updated with only that rectangular zones covering the previous position of a sprite and the new position and so doing so a sprite is remove and redrawn to its new state and position with only one operation.
* behavioral function linked to every object in the scene in order to manage its movement, state or intelligence in the case of a game npc.
* Map system with the representation of a number of map rooms compsed by a variable number of objects, 1 maximum door by wall, and links through these to doors to a different room of the map.
* Representation of an isometric object containing a graphic representation as a sprite, an a behavioral code. This representation is used by the map representation of the different objects contained in each room.

---

Frame rate measured:
* Medium time of elapsed in a frame: 666145 clock cycles => 5.25 frames per second (clock frequency = 3.5MHz)

Distribution of clock cycles elapsed per frame update by the different functionality blocks in the code:
* Physic engine: 200000 clock cycles
* bevavioral functions: 13905 clock cycles
* Object ordering objs: 65700 clock cycles
* Object 3d -> 2d projection: 15500 clock cycles
* Background restauration in second virtual buffer: 56000 clock cycles
* Sprite drawing to second virtual buffer: 208306 clock cycles
* Display buffer update from second virtual buffer: 90000 clock cycles

Note: These clock cycle measures have been taken using z88dk-gdb debugger with trace mode active and using the demo map and objects coded with this commit (070bed119e6f5b76d46306d3c3ceef8b5902a43f).

---

*Conclusion*: the frame rate obtained in this state is too low and it is necessary to apply optimizations to every of the functional blocks implemented and above all of them it is very necesary an optimization of the physic engine, the update of the graphic sprites and the ordering of reference coordinates.