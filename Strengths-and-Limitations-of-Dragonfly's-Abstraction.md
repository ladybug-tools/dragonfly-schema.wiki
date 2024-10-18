Working with dragonfly objects and the abstracted way that the represent Buildings can be very powerful. They can turn operations that would otherwise require many clicks, many lines of code, or lots of computational resources into something much simpler. However, this abstraction does come with some limitations. 

## Strengths of Dragonfly's Abstraction

### File Size and Memory Usage

Perhaps the most obvious advantage of abstracting building geometry is that the size of the schema files can be dramatically smaller, making it possible to represent large portions of the built environment without overwhelming memory use or hard drive space.  A typical urban district represented as a Dragonfly model can have a file size that is less than 1/10th the size of equivalent the Honeybee model, making Dragonfly models much more portable and share-able.

### Ease of Trading Accuracy Simulation Speed

When large models can take hours to simulate, it's useful to trade accuracy for simulation speed, particularly for initial test simulations. `Story` Multipliers in Dragonfly schema make it possible to delay this decision to trade until the moment of simulation process. So the same model can be used to represent different levels of detail depending on whether multipliers are used or not or floors are separated for roof/ground boundary conditions.

![Dragonfly Levels of Detail](https://github.com/user-attachments/assets/86a816a4-45d5-47b0-b2d1-83d1cdbd7b66)

Dragonfly also optionally supports the generation of plenum spaces if floor or ceiling heights of `Room2Ds` differ from that of their parent `Story`. This gives another "speed vs. accuracy" lever that can be pulled or not immediately before simulation:
[![Dragonfly Model plenum spaces](https://user-images.githubusercontent.com/5567574/92290909-027e3080-eee4-11ea-9486-89a87dc9ef1a.png)](https://user-images.githubusercontent.com/5567574/92290909-027e3080-eee4-11ea-9486-89a87dc9ef1a.png)

### Creation from Different Geometry Formats

One of the biggest strengths of representing building geometry as 2D extrusions grouped into `Stories` and `Buildings` is the ease of generating Model geometry for a wide variety of different geometry sources. The [classmethods on the Dragonfly `Building` object](https://www.ladybug.tools/dragonfly-core/docs/dragonfly.building.html) make it straightforward to generate models from building footprints, solid building massing, and detailed floor plans.

![Dragonfly Geometry Sources](https://github.com/user-attachments/assets/16779ce0-a7b0-45eb-958a-de20e27abc17)

### Export and Import from Common 2D formats

Another advantage of having building geometry represented in 2D formats is that Dragonfly Models can be easily exported to 2D formats that are common in the building industry. For example, Dragonfly models can be exported to geoJSON format with ease since all of the geometry is already in a 2D format (see below). It's also easier to produce visualizations of floor plans (eg. grids of daylight results) when the starting geometry is in 2D. Equivalent operations for Honeybee models would involve a lot more work and would likely be more prone to errors.

**A Dragonfly Model and it's geoJSON Export**
![Export to GeoJSON](https://github.com/user-attachments/assets/e7116710-872e-4b2d-928d-b187f371060f)

### Ease of Edibility

Yet another advantage is that such abstracted Dragonfly models can be easier to edit, enabling large changes like the deletion, replacement or addition of entire `Stories` or `Buildings`.  Operations like changing the window ratio of a Dragonfly Model are also much easier to perform than an equivalent operation in Honeybee. In this sense, Dragonfly Models evade some of the negative effects of "The Law of Design Inertia" where "the more detail that is put into the model, the more [human] energy is needed to edit it."  By keeping the information needed to describe the model to a minimum, it can more easily accommodate changes in design and the testing of new design strategies. Another example of using the 2D representation to make quick edits is that straight skeleton operations can be performed quickly yield geometry with core + perimeter zoning:
[![Dragonfly Model core + perimeter zoning](https://user-images.githubusercontent.com/5567574/92290926-11fd7980-eee4-11ea-8a52-8eb61ffec8bc.png)](https://user-images.githubusercontent.com/5567574/92290926-11fd7980-eee4-11ea-8a52-8eb61ffec8bc.png)


## Limitations of Dragonfly's Abstraction

However, all of this can come with significant limitations that are perhaps best summarized with the following depiction of a detailed BIM model in Dragonfly and Honeybee formats:

[![Sample Model in Dragonfly and Honeybee](https://user-images.githubusercontent.com/5567574/92287623-479c6580-eed8-11ea-999c-dcabc63f59d1.png)](https://user-images.githubusercontent.com/5567574/92287623-479c6580-eed8-11ea-999c-dcabc63f59d1.png)

While the Dragonfly representation of this model might be suitable for simple annual energy analysis or the sizing of HVAC systems (assuming the total amount of glazing and the room volumes match), there are many types of studies where such a representation would not be appropriate.  For example, an annual daylight study or a detailed thermal comfort mapping study would require the explicit representation of the gabled roof and individual windows in order to be accurate.

In this respect, Dragonfly models are not intended to be used for all types of buildings and types of studies. Instead, they aim to make use of the most common features of contemporary buildings (eg. extruded floor plates, repeating window patterns, etc.) to make the majority of cases easier to model and edit.