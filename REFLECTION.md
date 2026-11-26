# Reflection

Name: Nicolas Ernesto Hempe Ardila

Answer each question in 2–3 sentences.

Which hour has the peak, and how big is it?
15          102.4

**1. In Task 1, what did the shuffle do with the pairs your mapper produced? Why can the reducer only run once all mappers have finished?**

> The shuffle grouped all pairs with the same image path into a single key, regardless of which worker or partition produced them. The reducer must wait until all mappers have finished to ensure that every request for each image has been collected. Otherwise, some requests could be missed, resulting in incorrect totals.

**2. In Task 3, why did the original job give different answers with 1 and 4 workers? Why does moving the de-duplication into the reducer fix it, whatever the number of workers or partitions?**

> The original job produced different answers with one and four workers because the mapper used a global set called already_sent to track previously encountered pages. The original reducer uses len(values), which counts duplicate pages emitted by different workers. Since the reducer receives all values associated with each hour, it does not matter which worker or partition produced them.
Changing the number of workers, the number of partitions, or the processing order may affect execution speed, but never the final answer.

**3. The photo service from the lecture releases a new object-detection model and must re-tag 4 trillion stored photos. Which part of that job is the map step, is there a reduce step, and why would you run the computation on the machines that store the photos?**

> Map Step: Each worker loads a photo, runs the new object-detection model, and generates updated tags for that photo. The output could be a key-value pair such as (photo_id, detected_objects). Since each photo can be processed independently, the workload can be distributed across many machines. Reduce step: A reduce step is not necessary because each photo is processed independently, and there is no need to aggregate results across photos. Running the computation on the machines that already store the photos avoids transferring trillions of images across the network. This reduces network congestion, bandwidth consumption, processing time, and infrastructure costs. Instead of moving enormous amounts of data to the computation, the relatively small object-detection model is distributed to the machines storing the data.
