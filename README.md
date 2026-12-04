# AI Desk Object Sorter - Austin Cook

## Project Description
The purpose of this lab assignment is to learn the fundamentals of supervised machine learning, specifically image classification, by training a model, through the use of Teachable Model, to recognize common desk objects. The lab will also explore bias in AI with outcome of explorting the trained mdoel, and managing it within a GitHub repository, and recording objervations in README.

## Classes Identified
Class 1: Electric Pencel Shapener
Class 2: Sticky Notes
Class 3: Screwdriver

## Discusstion & Reflection

1. **Model Performance & Iteration:**
   * The first model was very accurate when it came to recognizing the specific items I had used photos of for training. When      the three objects  
   * The steps I took to iterate and improve the performance of the model included taking more pictures and mixing in different items so it could recognize what was and wasn't a screwdriver or a electric pencil sharpener. I also added in images of a pencil and pencil shavings within the pencil sharpener so it would still recognize the model would recognize the slight difference in its appearnce.
   * Since I added close to 50 pictures for both the sticky notes and the screwdriver, the model is able to instantly tell    what they are when set in front of the webcam.
2. **Challenges & Observations:**
   * When setting all three objects next to each other and point the web cam at them, the model seemed to more easily              recognize the shapener and the screwdriver. I believe this was the case due to the pencil sharpener and the screwdriver       having more defined silhouettes compared to the sticky notes, which essentially just look like three colored squares.
   * To make the sticky notes stick out more I took some images of them stack on top of each other in different positions and      some more of me flipping through each one. I would have taken some videos of of me flipping through those pages to but        they would haves came out as really blurry due to the dull lighting in my room. My web camera isn't very good. 
   * When I tried to show the camera a item that wasn't used in the model it would sometimes get confused and try to recognize it as one of the three items when it obviously wasn't
3. **Bias in AI:**
   * If the model was introduced to different variations of the same item that it wasn't trained, it might have trouble distingishing what it is based on its size, shape, and color.
   * If a model was trained solely on very bright, direct, lighting, it would have a difficult time getting any results in a dimly lit room. The model would have degraded accuracy, get confused by harsh shadows that create hard, sharp edges, and have to deal with a lack of fine detail. This, in turn, highlights a lack of robustness and a clear bias in the dataset. 
4. **Model Limitation & Usefullness:**
   * I think I could have taken even more pictures with different types of electric shapeners, screwdrivers, and videos of me flipping through the sticky note pads so that the model would have more distinctive idea of how different variations look. I tried to introduce the model to different items right next to the main item to see if that would lead to it being able to tell to the difference between what is and isn't the item in question, but I think ended up just confusing the model. I would just pick up pens and pencils with the screw driver.
   * Being able to download my trained model files allows me to run, share, and build upon the model without having to start over from scratch. Downloading the files also allows me to save checkpoints and multiple versions so I can dbug, benchmark, and track improvements over time.
5. **Real-World Applications & Ethics:**
   *  There are multipe real-world applications for image classification models. Image classification models can be used to make medical diagnostics through screening X-rays, MRIs, and skin lesions to make it easier to flag what type of diseases or fractures maybe ailing a patient. Image classification can also be used to inspect the quality of products during the on assembly lines to prevent quality control errors and to identify any diseases, weeds or pest throught the use of cameras mounted on drones.
   * One ethical concern when it comes to image classification would be how algrorithmic bias may lead to inaccurate results and information. It could also lead to malicious actors within corporations, the govenrment, law enforcement using it for mass surveillance such as with the recent controversy with flock cameras.
