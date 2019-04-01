### Sensitivity

The similarity of two faces is established by the [Euclidean Distance](https://en.wikipedia.org/wiki/Euclidean_distance) between their descriptors and the sensitivity determines how different the faces can be to continue to be considered as the same person.

A small value groups only very similar descriptors, resulting in many groups of the same person, but of great quality.
A higher value will be more flexible when differentiating the descriptors to group them, resulting in grouping the largest number of faces of the same person, but can make mistakes grouping similar people.

### Examples:
On my home server, for this test, I have 3033 images where our application found 1220 faces. Now we will see how our application detects people, according to the grouping of the most similar faces according to the sensitivity parameter.

#### Sensitivity 0.4:
With this parameter, 463 groups of similar people were found, but let's concentrate only on how the application detects me. The algorithm detected me in 383 faces and 42 different groups, with a main group of 326 faces that has no error, and in the smaller groups, he only confused me twice, once with a statue (WTF?. Well, these things happen) and again with a friend. This represents a 0.52% error.
Note that the individual groups are those that could not be grouped together. Since using a sensitivity of 0.4, only groups very similar descriptors. But the important thing is that it does not group it with erroneous people either.

#### Sensitivity 0.5: (Default value)
With this parameter, 186 groups of similar people were obtained. The algorithm detected me in 405 faces and only 4 different groups. The primary group contains the majority of the faces grouping 286 faces with few mistakes, But the second group is essentially trash since there is no real person who has a majority there and I only appear on 6 faces. If we differentiate, we have 3.62% error in the first group, which can be considered acceptable, but if we take into account all the errors we have a 19.75% error.

#### Comparation
![Comparison of sensitivities](https://services.delellis.com.ar/data/public/Face-recognition-0_4-VS-0_5-Thumb.jpeg)
[Full image to see comparation](https://services.delellis.com.ar/data/public/Face-recognition-0_4-VS-0_5.jpeg)

