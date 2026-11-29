## 3. SENet

### 14. What problem was SENet designed to address?
Standard convolutional layers treat all output feature channels as equally important and only look at small local patches at a time. **SENet** solves this by letting the network model **relationships between channels across the entire image** so it can boost useful feature channels and suppress irrelevant ones.

---

### 15. What does the squeeze operation do in an SE block?
The **squeeze** operation summarizes each 2D feature map (channel) into a **single number**. Instead of looking at a whole grid of pixels per channel, the network gets one overall "strength score" per channel across the entire image.

---

### 16. What role does global average pooling (GAP) play in an SE block?
**Global Average Pooling (GAP)** is how the squeeze step works. It calculates the average of all pixel values inside each channel's feature map, turning a full 2D grid into a single summary number without adding any trainable parameters.

---

### 17. What information in a feature map is compressed when GAP is applied?
GAP compresses **spatial location and layout details**—meaning *where* inside the image a feature appeared, its exact shape, and local pixel variations—into one single average value for that channel.

---

### 18. How does the excitation operation work in an SE block?
**Excitation** takes the summary vector from the squeeze step, lets all channels interact, and produces a **gating weight (between 0 and 1)** for each channel to decide which ones matter most for the current input.

It works through four stages:
1. **Channel compression (bottleneck):** A first fully connected layer shrinks the channel summary vector by a reduction ratio (commonly 16). This lets all channels mix and interact while keeping the parameter count small.
2. **Non-linear activation (ReLU):** A **ReLU** layer adds non-linearity so the network can learn complex relationships across different channels.
3. **Channel expansion:** A second fully connected layer expands the compressed vector back up to the original number of channels.
4. **Gate scoring (Sigmoid):** A **sigmoid** activation maps each channel's final score to a weight between **0** and **1**:
   * **Near 1:** Keep or emphasize this channel.
   * **Near 0:** Quiet down or suppress this channel.

---

### 19. Why are fully connected layers and a sigmoid activation function used in the excitation operation?
* **Fully connected layers:** They allow **every channel to communicate with every other channel** globally, and shrinking then expanding the channels keeps the model lightweight and prevents overfitting.
* **Sigmoid activation:** It turns each channel's output into an independent **0-to-1 gate score**. Unlike softmax (which forces all channels to compete and sum to 1), sigmoid lets multiple useful channels stay active at the same time.

---

### 20. What is the key mechanism by which an SE block improves network performance?
The key mechanism is **dynamic channel-wise feature recalibration** (the **scale** step). Each original feature channel is multiplied by its 0-to-1 gate score from excitation:
* Useful channels stay strong.
* Unhelpful channels get muted.

Because these scores are calculated fresh for every input, the network dynamically adapts which features to focus on with very little extra computation.
