## 4. Xception and Depthwise Separable Convolution

### 1. Foundation Model for Xception
**Xception** ("Extreme Inception") was built directly on the **Inception** architecture family (specifically **Inception v3**). It replaces Inception's multi-branch `1x1`, `3x3`, and `5x5` modules with a linear stack of **depthwise separable convolutions** and residual connections, testing the hypothesis that spatial correlations and cross-channel correlations can be completely decoupled.

---

### 2. What Is Group Convolution?
**Group convolution** splits input channels and filters into $G$ separate groups, processes each group independently, and concatenates the outputs together.
* Channels inside the same group mix together, while channels in different groups stay separate.
* Setting **groups = 1** gives a **standard convolution** (all channels connected).
* Setting **groups = $C_{\text{in}}$** gives a **depthwise convolution** (one group per channel).

  
![Standard 3x3 Convolution]([https://raw.githubusercontent.com/animatedai/animatedai.github.io/main/assets/convolution-animation-3x3-kernel.gif](https://animatedai.github.io/media/convolution-animation-3x3-kernel.gif))
![2-Group Convolution](https://raw.githubusercontent.com/animatedai/animatedai.github.io/main/assets/convolution-animation-3x3-kernel-2-groups.gif)

---

### 3. What Is Depthwise Convolution?
**Depthwise convolution** is group convolution taken to the extreme where **each input channel is its own group** (`groups = C_in`).
* Instead of one 3D filter spanning all channels at once, each channel gets its own flat $K \times K$ spatial filter (e.g., Red only talks to Red, Green only talks to Green, Blue only talks to Blue).
* Channels never mix with each other during this step, and the output channel count stays equal to the input channel count ($C_{\text{out}} = C_{\text{in}}$).

![Depthwise Convolution](https://raw.githubusercontent.com/animatedai/animatedai.github.io/main/assets/depthwise-convolution-animation-3x3-kernel.gif)

---

### 4. What Depthwise Separable Convolution Is
**Depthwise separable convolution** splits one heavy convolution into two lighter steps—decoupling **spatial filtering** from **channel mixing**:
1. **Depthwise convolution:** Filters each channel independently across height and width.
2. **Pointwise (`1x1`) convolution:** Blends information across all channels at each pixel location to produce the final output channels.

   
![Depthwise Separable Convolution](https://raw.githubusercontent.com/animatedai/animatedai.github.io/main/assets/depthwise-separable-convolution-animation-3x3-kernel.gif)


---

### 5. Standard Convolution vs. Depthwise Separable Convolution
* **Standard convolution:** Uses 3D filters (height $\times$ width $\times$ all input channels) that filter space and combine all channels simultaneously in a single step.
* **Depthwise separable convolution:** Separates those two jobs—first scanning space per channel independently (depthwise), then combining channels across the depth axis using `1x1` filters (pointwise).

For an input of shape $H \times W \times C_{\text{in}}$ with $C_{\text{out}}$ output channels and a $K \times K$ kernel:
* **Standard convolution parameters:** $K \times K \times C_{\text{in}} \times C_{\text{out}}$
* **Depthwise separable convolution parameters:** $(K \times K \times C_{\text{in}}) + (1 \times 1 \times C_{\text{in}} \times C_{\text{out}})$

---

### 6. How Depthwise Convolution Is Performed
1. Split an input feature map of $C$ channels into $C$ individual 2D sheets (1 channel per group).
2. Assign each sheet its own separate $K \times K \times 1$ spatial filter.
3. Slide each filter across the $H \times W$ spatial grid of **only its assigned channel** to produce $C$ separate 2D feature maps.
4. Concatenate all $C$ output maps back together into an $H \times W \times C$ feature map.

---

### 7. What Pointwise Convolution Is
**Pointwise convolution** is a standard convolution using a **$1 \times 1$ spatial kernel** ($1 \times 1 \times C_{\text{in}}$ per output filter).
* Because the kernel is $1 \times 1$, it does not scan neighboring pixels spatially—it looks at a single pixel column across all input channels at once.
* It blends features across channels (fixing the fact that depthwise convolution kept channels isolated), adds non-linearity when paired with an activation like ReLU, and cleanly changes the channel count from $C_{\text{in}}$ to $C_{\text{out}}$.

---

### 8. Advantages of Separating Depthwise and Pointwise Operations
* **Fewer parameters:** Avoids multiplying $K \times K$ spatial kernels across every input-to-output channel pair at once.
* **Lower computation (FLOPs / MACs):** Cuts down multiplications and additions dramatically while keeping strong accuracy.
* **Better cross-channel representation at low cost:** Depthwise handles spatial patterns per channel, while the lightweight `1x1` pointwise layer blends cross-channel clues (like combining edges with colors/textures) and resizes channel dimensions without scanning space again.

---

### 9. Why It Is Widely Used in Mobile and Lightweight Models
Mobile and edge devices (such as smartphones, wearables, and embedded sensors) have tight limits on **memory (RAM), storage size, latency, and battery life**:
* Fewer parameters mean **smaller model files** and lower memory usage.
* Fewer math operations mean **faster real-time inference** and **lower power consumption**.

Because it delivers strong accuracy at a fraction of the compute cost, depthwise separable convolution is a core building block in lightweight models like **MobileNet** (v1, v2, v3), **Xception**, and **EfficientNet** (via MBConv blocks).

## RGB Image Analogy: Standard vs. Depthwise vs. Depthwise Separable Convolution

Think of an **RGB image** (3 channels: **Red**, **Green**, **Blue**):

* **Standard Convolution (All together):**
  Takes a **3D brick filter** (`3 × 3 × 3`) that slices through Red, Green, and Blue **all at the same time** and adds their results together into **1 single output map**.

* **Depthwise Convolution (One channel at a time):**
  Splits Red, Green, and Blue apart into **3 separate flat sheets** and gives **each sheet its own 2D filter** (`3 × 3 × 1`):
  * Filter 1 slides over **Red only** $\rightarrow$ makes **Output 1**
  * Filter 2 slides over **Green only** $\rightarrow$ makes **Output 2**
  * Filter 3 slides over **Blue only** $\rightarrow$ makes **Output 3**
  * Finally, you stack those 3 outputs back together (`3` channels in $\rightarrow$ `3` channels out).

* **Depthwise Separable Convolution (DSC — One channel at a time, then mix together):**
  Takes the **Depthwise Convolution** output above and adds a second step (**Pointwise `1 × 1` Convolution**):
  * **Step 1 (Depthwise):** Red, Green, and Blue are each filtered separately (`3 × 3 × 1` each), producing the 3 stacked outputs (`Output 1`, `Output 2`, `Output 3`).
  * **Step 2 (Pointwise `1 × 1`):** A `1 × 1 × 3` filter pokes through all 3 stacked outputs at each pixel spot and blends them together into new combined output channels (for example, `3` channels in $\rightarrow$ `64` channels out).

### The Key Rule
* In **Depthwise Convolution**, channels **never talk to each other** (Red only looks at Red, Green only looks at Green, Blue only looks at Blue).
* In **Depthwise Separable Convolution (DSC)**, channels stay separate during Step 1, and **finally talk to each other in Step 2** through the `1 × 1` filter.

Animations from [Animated AI](https://animatedai.github.io/) ([GitHub Repo](https://github.com/animatedai/animatedai.github.io)):
Link to study: https://www.youtube.com/watch?v=vVaRhZXovbw (really helpful)
