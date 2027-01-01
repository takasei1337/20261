# Tờ A4 Công thức, Quy trình Giải tay & Câu bẫy Kinh điển — IT3190 (HUST)

> **Học phần:** IT3190 — Nhập môn Học máy và Khai phá dữ liệu (HUST) · **Mục tiêu:** Đọc lướt 30 phút trước giờ thi để ăn trọn toàn bộ bài tính tay & câu trắc nghiệm nhiều lựa chọn (lọc trực tiếp từ 203 câu hỏi thuộc 6 đề thật: CK 20211, 20221, 20222, bổ sung, 20242 & GK 20261).

---

## 1. Bản đồ 11 Chương IT3190 & Phân loại Bài toán

| Chương | Chủ đề cốt lõi (Slide HUST) | Khái niệm / Thuật toán trọng tâm | Dạng câu thi phổ biến |
| :---: | :--- | :--- | :--- |
| **1** | Nhập môn ML & DM | ML vs DM, $T\text{–}P\text{–}E$, KDD, Supervised vs Unsupervised, No-Free-Lunch | Lý thuyết định nghĩa, phân loại bài toán |
| **2** | Tiền xử lý & Biểu diễn dữ liệu | Làm sạch, điền khuyết, khử nhiễu (Binning/Outlier), chuẩn hóa, rời rạc hóa, giảm chiều | Rời rạc hóa đổi nhãn, chọn độ đo khoảng cách |
| **3** | Hồi quy tuyến tính & Điều chuẩn | OLS (Normal Eq., GD), Ridge ($L_2$), Lasso ($L_1$), đa thức vẫn tuyến tính theo $\mathbf{w}$ | Tính tay $m^{\ast}, n^{\ast}$, SSE, Loss Ridge; bẫy $\lambda$, $w_j=0$ |
| **4** | Đánh giá & Lựa chọn mô hình | Confusion Matrix, Precision/Recall/F1, ROC–AUC, MSE/MAE/$R^2$, Hold-out, Stratified, $k$-fold CV, Bias–Variance | Tính Accuracy/F1, xử lý mất cân bằng lớp, Overfit/Underfit |
| **5** | Mô hình Xác suất & Naive Bayes | Định lý Bayes, Naive Bayes, Laplace Smoothing, MLE, MAP, Full Bayesian, GMM/EM, PGM (LDA, HMM, CRF) | Tính $\hat{\sigma}_{\text{MLE}}$ (chia $N$), bẫy MLE vs MAP |
| **6** | $k$-Láng giềng gần nhất ($k$-NN) | Lazy learning, phi tham số, khoảng cách $L_1/L_2$/Hamming/Cosine, chuẩn hóa thang đo | Tính tay 3-NN / 7-NN, tác động $k$ nhỏ vs $k$ lớn |
| **7** | Cây quyết định & Ensemble | ID3 (Entropy, IG), C4.5 (Gain Ratio), CART (Gini/MSE), Pre/Post-pruning, Bagging/Random Forest, Boosting | Tính tay $H(S), IG$ chọn nút gốc; bẫy ID3 & RF |
| **8** | Máy vector hỗ trợ (SVM) | Lề $\frac{2}{\lVert \mathbf{w} \rVert}$, Hard/Soft-margin ($\xi_i, C$), Đối ngẫu Lagrange, Kernel Trick (Linear/Poly/RBF) | Xác định SV & $\xi_i>0$, tác động $C$, 3 bẫy SVM |
| **9** | Mạng nơ-ron nhân tạo (ANN) | Perceptron (Novikoff), Net input, Sigmoid/Tanh/ReLU/Softmax, Backprop (chain rule), Momentum, Vanishing Gradient | Tính phi tuyến theo $\mathbf{x}$ và $\mathbf{w}$, ưu điểm ReLU |
| **10** | Phân cụm (Clustering) | K-Means (SSE, cực tiểu địa phương, Elbow/Silhouette), HAC (Single/Complete/Average/Ward, Dendrogram) | Chạy tay K-means 2 vòng lặp, cập nhật tâm, bẫy $K$ |
| **11** | Luật kết hợp (Association Rules) | Support count vs Support, Confidence, Lift, Nguyên lý Apriori, cắt tỉa ứng viên $C_k$, nút thắt $C_2$ | Lọc ứng viên Apriori, bẫy giá cả & bộ nhớ $C_2$ |

**Quy trình KDD / Học máy chuẩn (GK 20261 Q13):**

$$
\text{Thu thập dữ liệu} \longrightarrow \text{Tiền xử lý dữ liệu} \longrightarrow \text{Mô hình hóa} \longrightarrow \text{Đánh giá kết quả}
$$

*(Không bao giờ đặt "Đánh giá kết quả" trước "Mô hình hóa"! **Data Understanding / EDA** = thống kê mô tả + trực quan hóa để hiểu đặc điểm cơ bản của dữ liệu; **Data Mining** = tìm mẫu/xu hướng/kết hợp **ẩn** trong dữ liệu lớn; **Data Transformation** thuộc **Tiền xử lý**, KHÔNG phải nhiệm vụ DM.)*

| Nhóm học | Dữ liệu huấn luyện | Bài toán & Thuật toán đại diện (IT3190) |
| :--- | :--- | :--- |
| **Có giám sát (Supervised)** | Có nhãn $(\mathbf{x}_i, y_i)$ | **Phân lớp (Classification):** Naive Bayes, KNN, Decision Tree (ID3/C4.5/CART), Random Forest, Logistic Regression, SVM, ANN.<br>**Hồi quy (Regression):** Linear Regression (OLS/Ridge/Lasso), KNN, CART, Random Forest, SVR, ANN. |
| **Không giám sát (Unsupervised)** | Không nhãn $\lbrace \mathbf{x}_i \rbrace$ | **Phân cụm (Clustering):** K-means, HAC, GMM (phân khúc thị trường, nhóm hành vi web).<br>**Giảm chiều:** PCA, SVD. **Luật kết hợp:** Apriori, FP-Growth. |
| **Bán giám sát (Semi-supervised)** | Ít có nhãn + nhiều không nhãn | Self-training, Label Propagation, bán giám sát đồ thị. |
| **Học tăng cường (RL)** | Tương tác môi trường (Reward) | Q-Learning, Policy Gradient (AlphaGo). |

| Cặp khái niệm hay bẫy | Bên A | Bên B |
| :--- | :--- | :--- |
| **Tham số vs Phi tham số** | **Parametric:** Số tham số cố định hữu hạn (OLS, Ridge/Lasso, Logistic, Naive Bayes, Linear SVM, ANN). | **Non-parametric:** Độ phức tạp tăng theo cỡ dữ liệu $N$ (KNN, Decision Tree, Kernel SVM). |
| **Lazy vs Eager Learning** | **Lazy (Instance-based):** **KNN** — không học mô hình tường minh, chỉ lưu dữ liệu (train nhanh nhất, test chậm $O(N\cdot d)$). | **Eager:** OLS, SVM, DT, RF, ANN, NB — tối ưu mô hình lúc train (train lâu hơn, test nhanh). |
| **Generative vs Discriminative** | **Generative:** Mô hình hóa $P(\mathbf{x}, y) = P(\mathbf{x}\mid y)P(y)$ (Naive Bayes, GMM, LDA, HMM). | **Discriminative:** Học trực tiếp $P(y\mid \mathbf{x})$ hoặc biên quyết định (Logistic Regression, SVM, ANN, CRF). |
| **Biến quan sát vs Biến ẩn** | **Observable variable:** Sự kiện/đại lượng đo lường trực tiếp trong thực tế. | **Latent variable:** Biến ẩn không quan sát trực tiếp (cụm ẩn GMM, chủ đề ẩn LDA). |

---

## 2. Bảng Công thức Tính tay & Quy trình Bấm máy (Theo quy ước HUST)

### 2.1. Tiền xử lý, Khoảng cách & Rời rạc hóa

- **Thống kê mô tả:** $\text{Mean} = \frac{1}{N}\sum x_i$; $\text{Median}$ = giá trị giữa sau sắp xếp; **Mode = giá trị lặp lại nhiều nhất**.
- **Chuẩn hóa (Normalization / Standardization):** đưa các thuộc tính số về cùng thang đo để tránh thuộc tính miền lớn áp đảo:

$$
\text{Min-Max: } x' = \frac{x - x_{\min}}{x_{\max} - x_{\min}} \in [0,1], \qquad \text{Z-score: } x' = \frac{x - \mu}{\sigma} \quad (\mu'=0, \sigma'=1)
$$

- **Xử lý nhiễu (Noisy data):** **Binning** (chia giỏ), **Outlier detection** (phát hiện ngoại lai). *(Normalization & Aggregation KHÔNG phải khử nhiễu!)*
- **Xử lý khuyết (Missing values):** Điền thủ công, điền **mean/median cùng lớp**, dùng hồi quy/Bayes. *(Chuẩn hóa KHÔNG xử lý khuyết!)*
- **Độ đo khoảng cách & Quy tắc chọn kiểu biến:**
  - **Euclidean ($L_2$):** $d_2(\mathbf{x},\mathbf{y}) = \sqrt{\sum_{j=1}^d (x_j - y_j)^2}$ — dùng cho **biến số/liên tục**.
  - **Manhattan ($L_1$):** $d_1(\mathbf{x},\mathbf{y}) = \sum_{j=1}^d |x_j - y_j| \ge 0$ — dùng cho **biến số/liên tục** (**KHÔNG** dùng cho định danh!).
  - **Minkowski ($L_p$):** $d_p(\mathbf{x},\mathbf{y}) = \left(\sum_{j=1}^d |x_j - y_j|^p\right)^{1/p}$ ($p=1 \to L_1$, $p=2 \to L_2$).
  - **Cosine Similarity:** $\cos(\mathbf{x},\mathbf{y}) = \frac{\mathbf{x}^T\mathbf{y}}{\lVert \mathbf{x} \rVert_2 \lVert \mathbf{y} \rVert_2} \in [-1, 1]$ (độ đo góc, phổ biến cho văn bản).
  - **Hamming:** $d_H(\mathbf{x},\mathbf{y}) = \sum_{j=1}^d \mathbb{I}(x_j \ne y_j)$ — **chuẩn cho biến định danh (nominal) / nhị phân**.
- **Rời rạc hóa có giám sát theo biên đổi nhãn (GK 20261 Q11):**
  1. Sắp xếp các mẫu **tăng dần** theo giá trị thuộc tính liên tục $x$.
  2. Mỗi vị trí liền kề có nhãn đổi ($Y \leftrightarrow N$) tạo 1 **ngưỡng cắt** $t_i = \frac{x_{\text{trước}} + x_{\text{sau}}}{2}$.
  3. Nếu có $k$ ngưỡng cắt $\implies$ chia thành **$k + 1$ khoảng rời rạc** (tương ứng $k+1$ giá trị định danh).

---

### 2.2. Đánh giá Mô hình, Hold-out, Cross-Validation & Bias–Variance

- **Confusion Matrix** *(CHỈ dùng cho **phân loại**, KHÔNG dùng cho hồi quy!)*:

$$
\text{Accuracy} = \frac{TP + TN}{TP + TN + FP + FN}, \quad \text{Precision } (P) = \frac{TP}{TP + FP}, \quad \text{Recall / Sensitivity / TPR} = \frac{TP}{TP + FN}
$$

$$
\text{Specificity (TNR)} = \frac{TN}{TN + FP}, \quad \text{FPR} = \frac{FP}{FP + TN} = 1 - \text{TNR}, \quad F_1 = \frac{2PR}{P + R} = \frac{2TP}{2TP + FP + FN}
$$

- **ROC & AUC:** Trục tung = $\text{TPR}$, trục hoành = $\text{FPR}$. $\text{AUC} = 1$: hoàn hảo; $\text{AUC} = 0.5$: đoán ngẫu nhiên.
- **Dữ liệu mất cân bằng lớp (VD: 99.9% spam, 0.1% thường):** **KHÔNG dùng Accuracy**; dùng **Precision/Recall cho từng lớp**, **F1**, **PR-AUC**.
- **Độ đo Hồi quy:**

$$
\text{MSE} = \frac{1}{N}\sum_{i=1}^N (y_i - \hat{y}_i)^2, \quad \text{RMSE} = \sqrt{\text{MSE}}, \quad \text{MAE} = \frac{1}{N}\sum_{i=1}^N |y_i - \hat{y}_i|, \quad R^2 = 1 - \frac{\sum (y_i - \hat{y}_i)^2}{\sum (y_i - \bar{y})^2}
$$

- **Chiến lược chia dữ liệu & Đánh giá:**
  - **Hold-out:** Chiến lược **đánh giá mô hình** (KHÔNG phải tiền xử lý hay thuật toán huấn luyện). Dùng **Stratified sampling (lấy mẫu phân tầng)** để khắc phục **mất cân bằng lớp** *(chỉ cho phân loại; không dùng cho hồi quy/không giám sát)*.
  - **$k$-fold Cross-Validation:** Vừa **đánh giá hiệu quả** vừa **lựa chọn siêu tham số/mô hình**; giảm ảnh hưởng xấu của sự ngẫu nhiên khi chia tập nhỏ; nhược điểm là **tốn thời gian** (huấn luyện $k$ lần; **LOOCV** với $k=N$ tốn $N$ lần, bias rất thấp).
  - **Model Evaluation vs Model Selection:** Gắn bó chặt chẽ, **KHÔNG độc lập với nhau**! Selection bao gồm cả chọn siêu tham số trong 1 họ mô hình lẫn chọn giữa nhiều mô hình khác nhau.
- **Overfitting vs Underfitting (Bias–Variance Tradeoff):**

| Hiện tượng | Lỗi huấn luyện | Lỗi tương lai (Test) | Nguyên nhân | Cách khắc phục chuẩn đề HUST |
| :--- | :---: | :---: | :--- | :--- |
| **Overfitting** (High Variance) | **Thấp** (khớp tốt hơn $h'$) | **Cao** (kém hơn $h'$) | Mô hình quá phức tạp, nhiễu dữ liệu, ít dữ liệu, chọn siêu tham số kém ($\lambda$ nhỏ, $k$ nhỏ, $C$ lớn) | **Thêm dữ liệu train**, **tăng Regularization ($\lambda$)**, tối ưu siêu tham số (CV), cắt tỉa cây, Dropout, Early stopping, Ensembling (Random Forest). |
| **Underfitting** (High Bias) | **Cao** (kém hơn $h'$) | **Cao** (kém hơn $h'$) | Mô hình quá đơn giản ($\lambda \to \infty$, $k$ quá lớn, $K$-means quá nhỏ) | **Tăng độ phức tạp mô hình**, thêm đặc trưng hữu ích, **giảm $\lambda$**. |

---

### 2.3. Hồi quy Tuyến tính (OLS) & Regularization (Ridge / Lasso)

- **Bản chất "tuyến tính":** $f(\mathbf{x}) = w_0 + \sum_{j=1}^M w_j \phi_j(\mathbf{x})$ là **tuyến tính theo bộ tham số $\mathbf{w}$**, KHÔNG bắt buộc tuyến tính theo đầu vào $x$ (hồi quy đa thức $w_0 + w_1 x + w_2 x^2$ vẫn là hồi quy tuyến tính!). Các hệ số $w_j$ có thể dương, âm hoặc $0$.
- **Hàm mất mát OLS (hàm lồi):**

$$
\mathbf{w}^{\ast}_{\text{OLS}} = \arg\min_{\mathbf{w}} \sum_{i=1}^N \left(y_i - w_0 - \sum_{j=1}^n w_j x_{ij}\right)^2 = (\mathbf{X}^T\mathbf{X})^{-1}\mathbf{X}^T\mathbf{y}
$$

  *(Nhược điểm OLS: $\mathbf{X}^T\mathbf{X}$ có thể không khả nghịch, tính nghịch đảo đắt khi nhiều chiều, dễ overfit.)*
- **Công thức bấm máy 1 biến $f(x) = w_0 + w_1 x$ (hay $mx + n$):**

$$
w_1 = \frac{\sum_{i=1}^N (x_i - \bar{x})(y_i - \bar{y})}{\sum_{i=1}^N (x_i - \bar{x})^2} = \frac{N\sum x_i y_i - (\sum x_i)(\sum y_i)}{N\sum x_i^2 - (\sum x_i)^2}, \qquad w_0 = \bar{y} - w_1 \bar{x}
$$

- **MẸO TÍNH NHANH GIÁ TRỊ HÀM MỤC TIÊU TỐI ƯU (cả OLS lẫn Ridge!):**

$$
L(\mathbf{w}^{\ast}) = \mathbf{y}^T\mathbf{y} - \mathbf{y}^T\mathbf{X}\mathbf{w}^{\ast} = \sum_{i=1}^N y_i^2 - \left(m^{\ast}\sum_{i=1}^N x_i y_i + n^{\ast}\sum_{i=1}^N y_i\right)
$$

  *(Không cần thay từng điểm vào rồi bình phương từng cái — rút ngắn 70% thời gian bấm máy!)*
- **Ridge ($L_2$) vs Lasso ($L_1$):**

| Tiêu chí | Ridge Regression ($L_2$) | Lasso Regression ($L_1$) |
| :--- | :--- | :--- |
| **Hàm mục tiêu (Quy ước HUST!)** | $\sum (y_i - \hat{y}_i)^2 + \lambda \lVert \mathbf{w} \rVert_2^2$ | $\sum (y_i - \hat{y}_i)^2 + \lambda \lVert \mathbf{w} \rVert_1$ |
| **Nghiệm đóng** | $\mathbf{w}^{\ast} = (\mathbf{X}^T\mathbf{X} + \lambda \mathbf{I})^{-1}\mathbf{X}^T\mathbf{y}$ *(luôn khả nghịch khi $\lambda>0$)* | Không có nghiệm đóng tổng quát (vùng ràng buộc hình thoi có đỉnh nhọn) |
| **Tác dụng trọng số** | Thu nhỏ đều các trọng số gần $0$, xử lý đa cộng tuyến | **Tạo nghiệm thưa** — ép nhiều $w_j = 0$ $\implies$ **chọn lọc thuộc tính (feature selection)** |
| **Ảnh hưởng $\lambda$** | $\lambda \to 0$: về OLS $\to$ dễ **overfit**; $\lambda \to +\infty$: $\mathbf{w}^{\ast}\to\mathbf{0}$ $\to$ **underfit**; $\lambda > 0$ làm **tăng lỗi train** so với OLS. | Lưu ý bẫy (GK 20261 Q6): $w_j = 0$ **KHÔNG suy ra $x_j$ độc lập thống kê với $y$** (có thể do đa cộng tuyến, quan hệ phi tuyến, hoặc $\lambda$ lớn). |

> **QUY ƯỚC ĐỀ HUST (GK 20261 Q24):** Với $f(x) = mx + n$, Ridge phạt **cả $m$ lẫn $n$**: $L(m,n) = \sum (mx_i + n - y_i)^2 + \lambda(m^2 + n^2)$, giải hệ $2 \times 2$:

```math
\begin{pmatrix} \sum x_i^2 + \lambda & \sum x_i \\ \sum x_i & N + \lambda \end{pmatrix} \begin{pmatrix} m^{\ast} \\ n^{\ast} \end{pmatrix} = \begin{pmatrix} \sum x_i y_i \\ \sum y_i \end{pmatrix}
```

---

### 2.4. Xác suất: Bayes, Naive Bayes, MLE vs MAP

- **Định lý Bayes:**

$$
\underbrace{P(y \mid \mathbf{x})}_{\text{Posterior (hậu nghiệm)}} = \frac{\overbrace{P(\mathbf{x} \mid y)}^{\text{Likelihood (hợp lý)}} \cdot \overbrace{P(y)}^{\text{Prior (tiên nghiệm)}}}{\underbrace{P(\mathbf{x})}_{\text{Evidence}}}
$$

- **Naive Bayes:** Giả định các thuộc tính $x_1, \dots, x_d$ **độc lập có điều kiện** khi biết nhãn $y$:

$$
\hat{y} = \arg\max_y P(y)\prod_{j=1}^d P(x_j \mid y)
$$

- **Laplace Smoothing (Add-$\alpha$, thường $\alpha=1$)** — chống xác suất bằng $0$:

$$
\hat{P}(x_j = v \mid y) = \frac{\text{count}(x_j = v, y) + \alpha}{N_y + \alpha \cdot K_j} \qquad (K_j: \text{số giá trị phân biệt của thuộc tính } j)
$$

- **MLE cho phân bố chuẩn $\mathcal{N}(\mu, \sigma^2)$ — CHÚ Ý MẪU SỐ $N$ (GK 20261 Q1!):**

$$
\hat{\mu}_{\text{MLE}} = \frac{1}{N}\sum_{i=1}^N x_i, \qquad \hat{\sigma}_{\text{MLE}} = \sqrt{\frac{1}{N}\sum_{i=1}^N (x_i - \hat{\mu}_{\text{MLE}})^2}
$$

  *(Đề HUST hỏi "ước lượng tham số tối ưu" của $\mathcal{N}(\mu,\sigma)$ $\implies$ chia $\mathbf{N}$, KHÔNG chia $N-1$!)*
- **So sánh MLE vs MAP vs Full Bayesian:**

| Phương pháp | Công thức | Cần Prior $P(\theta)$? | Kết quả đầu ra | Liên hệ & Vai trò |
| :--- | :--- | :---: | :--- | :--- |
| **MLE** | $\arg\max_\theta P(\mathcal{D}\mid\theta)$ | **Không** | Ước lượng điểm $\hat{\theta}$ | Học tham số từ tập train & suy diễn ($\arg\max_y P(x\mid y)$); dễ overfit khi ít dữ liệu; là trường hợp riêng của MAP khi prior đều. |
| **MAP** | $\arg\max_\theta P(\mathcal{D}\mid\theta)P(\theta)$ | **CÓ** (cần siêu tham số prior) | **Ước lượng điểm** (mode hậu nghiệm — **KHÔNG** phải toàn bộ phân bố!) | Học tham số & suy diễn (Naive Bayes). Prior **Gaussian $\leftrightarrow$ Ridge ($L_2$)**; Prior **Laplace $\leftrightarrow$ Lasso ($L_1$)**. |
| **Full Bayesian** | $P(\theta\mid\mathcal{D}) = \frac{P(\mathcal{D}\mid\theta)P(\theta)}{P(\mathcal{D})}$ | **CÓ** | **Toàn bộ phân bố hậu nghiệm** | Dự đoán tích phân trên mọi $\theta$; tính toán phức tạp nhất. |

---

### 2.5. Cây Quyết định (ID3 / C4.5 / CART) & Ensemble

- **Độ hỗn tạp (Impurity) & Tiêu chí phân nhánh:**
  - **Entropy:** $H(S) = -\sum_{c=1}^C p_c \log_2 p_c$ ($0 \le H(S) \le \log_2 C$; $H=0$ khi thuần khiết 100%, $H=1$ khi nhị phân 50–50).
  - **Bảng tra nhanh Entropy nhị phân (đỡ bấm máy):** $H(0,1)=0$; $H(\frac{1}{5},\frac{4}{5})\approx\mathbf{0.722}$; $H(\frac{1}{4},\frac{3}{4})\approx\mathbf{0.811}$; $H(\frac{1}{3},\frac{2}{3})\approx\mathbf{0.918}$; $H(\frac{2}{5},\frac{3}{5})\approx\mathbf{0.971}$; $H(\frac{1}{2},\frac{1}{2})=\mathbf{1.000}$.
  - **Information Gain (ID3):** $IG(S, A) = H(S) - \sum_{v \in \text{Val}(A)} \frac{|S_v|}{|S|} H(S_v)$. Chọn $A$ có **$IG$ lớn nhất** (tức $H(S\mid A)$ nhỏ nhất).
    - *Nhược điểm $IG$:* Thiên vị thuộc tính có rất nhiều giá trị phân biệt (như ID) $\implies$ **C4.5** dùng **Gain Ratio** $= \frac{IG(S,A)}{\text{SplitInfo}(S,A)}$, với $\text{SplitInfo}(S,A) = -\sum_v \frac{|S_v|}{|S|}\log_2 \frac{|S_v|}{|S|}$.
  - **Gini Index (CART):** $\text{Gini}(S) = 1 - \sum_{c=1}^C p_c^2$, $\text{Gini}_{\text{split}}(S, A) = \sum_v \frac{|S_v|}{|S|}\text{Gini}(S_v)$ (chọn **nhỏ nhất**).
- **Tính chất cốt lõi:**
  - Đẩy thuộc tính giảm hỗn tạp **nhiều nhất** lên gần **nút gốc**, giảm ít về gần **nút lá**; dự đoán mẫu mới đi theo **đúng 1 đường đi duy nhất** từ gốc đến lá.
  - **ID3 chỉ dùng cho phân loại**; **CART & Random Forest** dùng cho **cả phân loại lẫn hồi quy**.
  - Các mẫu tại nút lá **không bắt buộc cùng 1 lớp** (sau khi cắt tỉa/dừng sớm/trùng đặc trưng khác nhãn $\to$ lấy lớp đa số).
- **Chống Overfitting trên cây:** (1) **Pre-pruning** (dừng phát triển cây sớm) và (2) **Post-pruning / Rule post-pruning** (mọc đầy đủ rồi cắt tỉa — thường chính xác hơn dừng sớm vì tránh *horizon effect*).
- **Ensemble Learning:**
  - **Bagging / Random Forest:** Huấn luyện các cây **song song** trên mẫu **bootstrap** + chọn ngẫu nhiên tập con thuộc tính ở mỗi nút; **KHÔNG cắt tỉa từng cây** (giữ bias thấp); bỏ phiếu/lấy trung bình để **giảm Variance (ngăn overfitting)**.
  - **Boosting (AdaBoost / GBDT):** Huấn luyện **tuần tự**, tăng trọng số các mẫu bị đoán sai ở vòng trước $\implies$ chủ yếu **giảm Bias**.

---

### 2.6. $k$-Láng giềng Gần nhất ($k$-NN)

- **Dự đoán:** Phân loại = **biểu quyết đa số** trong $k$ láng giềng gần nhất; Hồi quy = **trung bình** (hoặc trung bình trọng số nghịch đảo khoảng cách) của $k$ láng giềng.
- **Mẹo tính tay:** Để so sánh khoảng cách Euclidean, chỉ cần tính $d^2 = \sum (x_j - z_j)^2$ (không cần khai căn); nhớ đọc kỹ đề dùng **Euclidean** hay **Manhattan**!
- **Đặc tính hay thi:**
  - **Lazy learning:** Thời gian huấn luyện **nhỏ nhất** (chỉ lưu dữ liệu); độ phức tạp dự đoán **phụ thuộc trực tiếp vào số mẫu huấn luyện $N$** ($O(N\cdot d)$).
  - **Chuẩn hóa:** Bất kể số lượng thuộc tính số ít hay nhiều, chuẩn hóa về cùng thang đo luôn giúp tăng độ chính xác.
  - **$k$ quá nhỏ** ($k=1$): rất nhạy với nhiễu/ngoại lai $\to$ dễ **overfit** (high variance).
  - **$k$ quá lớn** ($k \to N$): vùng lân cận bao trùm nhiều lớp $\to$ dự đoán **hiển nhiên (trivial)** (lớp đa số / trung bình toàn cục) & **underfit** (high bias).

---

### 2.7. Mạng Nơ-ron Nhân tạo (ANN) & Perceptron

- **Perceptron:** Đầu ra $\in \lbrace -1, +1 \rbrace$; chỉ phân tách dữ liệu **tuyến tính** (không giải được bài toán XOR). **Định lý hội tụ Novikoff:** Đảm bảo hội tụ sau hữu hạn bước **nếu dữ liệu phân tách tuyến tính** (không phụ thuộc khởi tạo trọng số $=0$).
- **Hồi quy Logistic (Logistic Regression — phân loại nhị phân tuyến tính):**

$$
P(y=1\mid\mathbf{x}) = \sigma(\mathbf{w}^T\mathbf{x}+b) = \frac{1}{1+e^{-(\mathbf{w}^T\mathbf{x}+b)}}, \qquad \mathcal{L}_{\text{BCE}} = -\frac{1}{N}\sum_{i=1}^N \Big[y_i\ln \hat{y}_i + (1-y_i)\ln(1-\hat{y}_i)\Big]
$$

  *(Lưu ý GK 20261 Q20: Hồi quy tuyến tính chỉ dùng cho **bài toán hồi quy**; phân loại tuyến tính dùng **Logistic Regression** hoặc SVM!)*
- **Cấu trúc 1 nơ-ron:** Tính *net input* $z = \sum_i w_i x_i + b$ $\longrightarrow$ **Hàm kích hoạt** $g(z)$ nhận *net input* $z$ để **tính đầu ra của nơ-ron** *(không tác động trực tiếp lên vector đầu vào thô!)*.
- **Các hàm kích hoạt hay hỏi:**
  - **Sigmoid:** $\sigma(z) = \frac{1}{1+e^{-z}} \in (0,1)$, $\sigma'(z) = \sigma(z)(1-\sigma(z)) \le 0.25$ (dễ **Vanishing Gradient**, hay dùng ở tầng ra phân loại nhị phân).
  - **Tanh:** $\tanh(z) \in (-1, 1)$, zero-centered, vẫn bão hòa ở 2 đầu.
  - **ReLU:** $\max(0, z)$, đạo hàm $1$ khi $z>0$, $0$ khi $z<0$ $\implies$ **tính lan truyền ngược gradient nhanh hơn** & tránh tiêu biến gradient ở vùng dương (CK 20211 Q2, 20221 Q5).
  - **Softmax:** $\text{Softmax}(z_k) = \frac{e^{z_k}}{\sum_j e^{z_j}}$ (tầng ra phân loại nhiều lớp, tổng xác suất $= 1$).
- **Backpropagation:** 2 pha (lan truyền xuôi tính dự đoán & loss $\to$ lan truyền ngược lỗi bằng **quy tắc dây chuyền / chain rule** cập nhật trọng số theo GD/SGD/Mini-batch/Adam; thêm **Momentum** để ổn định đạo hàm).
- **Tính phi tuyến (BẪY CỰC MẠNH!):**
  - Một mạng có thể dùng **nhiều hàm kích hoạt khác nhau** giữa các tầng; vẫn có thể tổng quát hóa tốt dù số trọng số $> N$ (nhờ regularization).
  - Mạng nơ-ron phi tuyến là hàm phi tuyến theo **cả tín hiệu đầu vào $\mathbf{x}$ lẫn bộ trọng số $\mathbf{w}$** $\implies$ bài toán tối ưu **không lồi** theo $\mathbf{w}$.
  - Nhưng **KHÔNG phải TẤT CẢ mạng nơ-ron** đều phi tuyến theo $\mathbf{w}$: mạng 1 tầng dùng hàm kích hoạt đồng nhất $g(z)=z$ cho $f(\mathbf{x};\mathbf{w},b)=\mathbf{w}^T\mathbf{x}+b$ là **tuyến tính theo $\mathbf{w}$**!

---

### 2.8. Support Vector Machines (SVM)

- **Siêu phẳng phân tách:** $\mathbf{w}^T\mathbf{x} + b = 0$; khoảng cách từ $\mathbf{x}_i$ đến siêu phẳng: $\frac{|\mathbf{w}^T\mathbf{x}_i + b|}{\lVert \mathbf{w} \rVert}$; **độ rộng lề (margin):** $\frac{2}{\lVert \mathbf{w} \rVert}$.
- **Hard-margin SVM** (dữ liệu phân tách tuyến tính):

$$
\min_{\mathbf{w}, b} \frac{1}{2}\lVert \mathbf{w} \rVert^2 \quad \text{s.t.} \quad y_i(\mathbf{w}^T\mathbf{x}_i + b) \ge 1,\;\forall i
$$

  - Các **Support Vectors (SV)** ($\alpha_i > 0$) nằm **đúng trên siêu phẳng lề dương** ($\mathbf{w}^T\mathbf{x}+b=+1$) hoặc **lề âm** ($\mathbf{w}^T\mathbf{x}+b=-1$).
- **Soft-margin SVM** (cho phép vi phạm lề bằng biến bù $\xi_i \ge 0$):

$$
\min_{\mathbf{w}, b, \boldsymbol{\xi}} \frac{1}{2}\lVert \mathbf{w} \rVert^2 + C\sum_{i=1}^m \xi_i \quad \text{s.t.} \quad y_i(\mathbf{w}^T\mathbf{x}_i + b) \ge 1 - \xi_i,\;\xi_i \ge 0
$$

  - **Vị trí điểm theo $\xi_i$ (hay thi nhất!):**
    - Ngoài lề đúng phía ($y_i f(\mathbf{x}_i) > 1$) hoặc nằm đúng trên lề ($=1$) $\implies \xi_i = 0$.
    - **Bên trong lề** ($0 < y_i f(\mathbf{x}_i) < 1$) $\implies 0 < \xi_i < 1$ ($\xi_i \ne 0$).
    - **Bị phân loại sai lớp** ($y_i f(\mathbf{x}_i) \le 0$) $\implies \xi_i \ge 1$ ($\xi_i \ne 0$).
  - **Ảnh hưởng của hằng số phạt $C$:**
    - **$C$ lớn** (VD: $C=100$): phạt lỗi rất nặng $\to$ lề **hẹp** $\to$ dễ **overfitting**, nhạy với ngoại lai.
    - **$C$ nhỏ**: ưu tiên cực đại lề $\to$ lề **rộng hơn** $\to$ **giảm overfitting** & **ít nhạy cảm với ngoại lai** (quá nhỏ thì underfit).
- **Bài toán đối ngẫu (Lagrange cho ràng buộc bất đẳng thức tuyến tính) & Kernel Trick:**

$$
\max_{\boldsymbol{\alpha}} \sum_{i=1}^m \alpha_i - \frac{1}{2}\sum_{i=1}^m \sum_{j=1}^m \alpha_i \alpha_j y_i y_j (\mathbf{x}_i^T \mathbf{x}_j) \quad \text{s.t.} \quad \sum_{i=1}^m \alpha_i y_i = 0,\; 0 \le \alpha_i \le C
$$

  - Chỉ phụ thuộc vào **tích vô hướng $\mathbf{x}_i^T \mathbf{x}_j$** (không cần tọa độ riêng lẻ $\mathbf{x}_i$) $\implies$ thay bằng **Kernel** $K(\mathbf{x}_i,\mathbf{x}_j) = \phi(\mathbf{x}_i)^T\phi(\mathbf{x}_j)$:
    - **Linear:** $\mathbf{x}_i^T\mathbf{x}_j$; **Polynomial:** $(\mathbf{x}_i^T\mathbf{x}_j + c)^d$; **RBF/Gaussian:** $\exp(-\gamma\lVert \mathbf{x}_i - \mathbf{x}_j \rVert^2)$.
- **3 Định lý chống bẫy SVM (CK 20211 Q9, 20221 Q17):**
  1. **Luôn có $\ge 2$ vector hỗ trợ** (không thể có 0 SV vì sẽ kéo theo $\mathbf{w}=\mathbf{0}$).
  2. SVM tối ưu **KHÔNG thể dự đoán sai toàn bộ tập huấn luyện** (vì sẽ có hàm mục tiêu $> Cm$, tệ hơn nghiệm tầm thường $\mathbf{w}=\mathbf{0}, b=0$ có giá trị $Cm$).
  3. Số lượng vector hỗ trợ **CÓ phụ thuộc** vào kích thước tập huấn luyện $m$ (và $C$).

---

### 2.9. Phân cụm: K-Means & Phân cụm Phân cấp (HAC)

- **K-Means** (học không giám sát, $K$ cố định cho trước — không tự điều chỉnh, không yêu cầu số chiều $\le N$):
  - **Hàm mục tiêu (WCSS / SSE):** $J = \sum_{k=1}^K \sum_{\mathbf{x}_i \in C_k} \lVert \mathbf{x}_i - \boldsymbol{\mu}_k \rVert_2^2$ (không lồi).
  - **4 bước giải tay:** (1) Khởi tạo $K$ tâm $\boldsymbol{\mu}_1,\dots,\boldsymbol{\mu}_K$ $\to$ (2) Gán mỗi $\mathbf{x}_i$ vào cụm có $d(\mathbf{x}_i, \boldsymbol{\mu}_k)$ nhỏ nhất $\to$ (3) Cập nhật tâm $\boldsymbol{\mu}_k = \frac{1}{|C_k|}\sum_{\mathbf{x}_i\in C_k}\mathbf{x}_i$ $\to$ (4) Lặp đến khi cụm/tâm không đổi.
  - **Tính chất vàng:**
    - Đảm bảo hội tụ sau hữu hạn bước tới **cực tiểu địa phương** (KHÔNG đảm bảo cực tiểu toàn cục!).
    - **Nhạy cảm với khởi tạo** (chạy nhiều lần độc lập, chọn lần có $\frac{1}{N}\sum\lVert \mathbf{x}_i - \boldsymbol{\mu}_{z_i} \rVert^2$ **nhỏ nhất**) và **nhạy cảm với ngoại lai (outliers)**.
    - Chỉ tốt với cụm **hình cầu/lồi** (kém với cụm cong/mật độ khác nhau).
    - Tăng $K \implies$ lỗi huấn luyện $J$ giảm dần ($J=0$ khi $K=N$), làm tăng độ phức tạp và dễ **overfit** (KHÔNG phải underfit!).
    - Chọn $K$: **Phương pháp khuỷu tay (Elbow)** & **Silhouette Score** $s(i) = \frac{b(i)-a(i)}{\max(a(i), b(i))} \in [-1, 1]$.
- **HAC (Hierarchical Agglomerative Clustering):** Bắt đầu mỗi điểm là 1 cụm $\to$ gộp dần 2 cụm gần nhất $\to$ biểu diễn bằng **Dendrogram** (cắt ngang ở mức chiều cao tương ứng để lấy $K$ cụm):
  - **Single linkage:** $d(A,B) = \min_{a\in A, b\in B} d(a,b)$ — dễ bị hiệu ứng dây chuyền (*chaining*).
  - **Complete linkage:** $d(A,B) = \max_{a\in A, b\in B} d(a,b)$ — tạo cụm chặt, gọn, nhạy outlier.
  - **Average linkage:** Trung bình mọi cặp $(a,b)$. **Ward:** Gộp 2 cụm làm tăng tổng bình phương sai số nội cụm (SSE) ít nhất.

---

### 2.10. Luật Kết hợp (Association Rules) & Apriori

- **Công thức bắt buộc nhớ (phân biệt Support Count vs Support!):**

$$
\text{Support count: } \sigma(X) = \text{Tổng số giao dịch chứa } X, \qquad \text{Support: } s(X) = \frac{\sigma(X)}{N}
$$

$$
\text{Support}(X \to Y) = s(X \cup Y) = \frac{\sigma(X \cup Y)}{N}, \qquad \text{Confidence}(X \to Y) = \frac{s(X \cup Y)}{s(X)} = \frac{\sigma(X \cup Y)}{\sigma(X)}
$$

```math
\text{Lift}(X \to Y) = \frac{\text{Confidence}(X \to Y)}{s(Y)} = \frac{s(X \cup Y)}{s(X)\,s(Y)} \quad \begin{cases} > 1: & \text{tương quan dương (có ích)} \\ = 1: & \text{độc lập} \\ < 1: & \text{tương quan âm} \end{cases}
```

- **Nguyên lý Apriori (Tính chất đóng xuống / Anti-monotonicity):**
  - Mọi tập con của tập phổ biến đều phổ biến.
  - **Mọi tập cha chứa tập KHÔNG phổ biến chắc chắn KHÔNG phổ biến** (dùng để cắt tỉa ứng viên $C_k$ ngay trước khi quét CSDL!).
- **2 bước sinh luật:** (1) Cắt tỉa mọi tập/luật có $\text{support} < \text{minsup}$; (2) Sinh các luật có $\text{confidence} \ge \text{minconf}$.
- **Quy trình giải tay Apriori nhanh:** Đếm $L_1$ ($\sigma \ge \text{minsup}$) $\to$ Ghép $L_1 \bowtie L_1$ tạo $C_2$, lọc ra $L_2$ $\to$ Ghép $L_{k-1} \bowtie L_{k-1}$ tạo $C_k$, **cắt tỉa ngay** mọi ứng viên chứa tập con cỡ $k-1$ không thuộc $L_{k-1}$ $\to$ Dừng khi $L_k = \emptyset$.
- **4 đặc điểm hay thi về Apriori:**
  1. **Nút thắt cổ chai lớn nhất:** Bước **sinh tập ứng viên ($C_k$)** (động lực ra đời FP-Growth).
  2. **Tiêu tốn bộ nhớ lớn nhất:** Tìm tập thường xuyên cỡ 2 (**2-itemsets / $C_2$**), vì có $\binom{|L_1|}{2} = O(n^2)$ cặp mà không thể cắt tỉa bằng $L_1$.
  3. **Số vòng lặp:** Tăng tuyến tính theo **kích thước của tập mục thường xuyên lớn nhất ($k_{\max}$)**.
  4. **Giá sản phẩm:** Apriori cơ bản chỉ xét giao dịch nhị phân (có/không xuất hiện) $\implies$ **giá cả không ảnh hưởng** chất lượng thuật toán.

---

## 3. Top 18 Câu bẫy Kinh điển Lặp lại trong 6 Đề thật HUST

| # | Phát biểu BẪY hay gài trong đề | Sự thật & Đáp án đúng | Xuất hiện ở đề |
| :-: | :--- | :--- | :--- |
| **1** | "Hàm tuyến tính có lỗi thực nghiệm $=0$ thì tổng quát hóa tốt nhất / có thể bị kém khớp" | **SAI cả hai!** Lỗi train $=0$ vẫn có thể **quá khớp** (tổng quát hóa rất tệ) và **không thể kém khớp** (vì lỗi train đã $=0$). | CK 20242 Q1 |
| **2** | "Không gian hàm $\mathbf{F}$ và không gian tham số $\mathbf{W}$ là một / giao nhau" | **SAI!** Chúng **không giao nhau** ($\mathbf{F}\cap\mathbf{W}=\emptyset$) vì chứa 2 loại đối tượng toán học khác nhau (hàm số vs vector). | CK 20211 Q11, CK 20242 Q35 |
| **3** | "Học máy cung cấp phương pháp tăng tốc tính toán của máy tính" | **SAI!** ML phân tích dữ liệu & dự đoán quan sát tương lai; **không** tăng tốc phần cứng/tính toán máy tính. | CK 20211 Q42, 20221 Q10, 20242 Q31, GK 20261 Q10 |
| **4** | "Hồi quy tuyến tính phải tuyến tính theo đầu vào $x$; hệ số góc/bias phải dương" | **SAI!** Tuyến tính theo **tham số $\mathbf{w}$** (đa thức vẫn tuyến tính); hệ số $w_j$ có thể dương, âm hoặc $0$. | CK 20211 Q8, 20221 Q20, 20222 Q17, 20242 Q38 |
| **5** | "MAP không cần tri thức tiên nghiệm; MAP ước lượng toàn bộ phân bố hậu nghiệm" | **SAI cả hai!** MAP **BẮT BUỘC cần prior** $P(\theta)$ và chỉ là **ước lượng điểm** (mode), không tính cả phân bố hậu nghiệm. | CK 20211 Q19, CK 20222 Q27 |
| **6** | "Trong SVM, số vector hỗ trợ độc lập với $m$; có thể có 0 SV; có thể đoán sai hết tập train" | **SAI cả ba!** Số SV **phụ thuộc $m$ và $C$**, luôn có $\ge 2$ SV, và SVM tối ưu không thể sai toàn bộ tập train. | CK 20211 Q9, CK 20221 Q17 |
| **7** | "Giảm chiều dữ liệu KHÔNG thể làm tiền xử lý cho Decision Tree / K-means / ANN" | **SAI!** Đáp án là **True** — giảm chiều hoàn toàn dùng được làm bước tiền xử lý cho cả 3 thuật toán này. | CK 20211 Q39, CK 20221 Q16 |
| **8** | "Khoảng cách Manhattan dùng cho biến định danh (nominal)" | **SAI!** Manhattan ($L_1$) & Euclidean ($L_2$) chỉ dùng cho **biến số/liên tục**; biến định danh dùng **Hamming**. | CK 20211 Q25, 20221 Q22, 20222 Q21, 20242 Q19, GK 20261 Q5 |
| **9** | "K-means không có hàm lỗi; không bị overfit; tăng $K$ gây underfit; tự chọn $K$" | **SAI tất cả!** K-means tối ưu hàm lỗi SSE, $K$ cho trước, tăng $K$ làm giảm lỗi train & dễ **overfit** (underfit khi $K$ nhỏ). | CK 20221 Q15, CK 20242 Q4, Q34 |
| **10** | "TẤT CẢ mạng nơ-ron đều tính hàm phi tuyến theo trọng số $\mathbf{w}$" | **SAI (False)!** Mạng 1 tầng kích hoạt tuyến tính $g(z)=z$ là hàm **tuyến tính** theo $\mathbf{w}$. *(Còn mạng phi tuyến thì phi tuyến theo cả $\mathbf{x}$ lẫn $\mathbf{w}$!)* | CK 20211 Q35, Q38, 20221 Q18, 20222 Q36 |
| **11** | "Đánh giá mô hình và Lựa chọn mô hình là hai thứ độc lập với nhau" | **SAI!** Chúng gắn bó chặt chẽ, **không độc lập** (chọn mô hình dựa trên đánh giá; đánh giá thường lồng bước chọn). | CK 20222 Q11, CK 20242 Q8, GK 20261 Q15 |
| **12** | "Random Forest cần cắt tỉa từng cây / dùng để xử lý kém khớp (underfitting)" | **SAI cả hai!** RF **không cắt tỉa từng cây** (mọc sâu để bias thấp) và dùng để **giảm variance / ngăn overfitting**. | CK 20242 Q10, GK 20261 Q4 |
| **13** | "Tiền xử lý dữ liệu giữ nguyên toàn bộ thông tin của tập dữ liệu gốc" | **SAI!** Tiền xử lý (lọc nhiễu, rời rạc hóa, giảm chiều...) thường chấp nhận **mất một phần thông tin** không quan trọng. | CK 20242 Q26 |
| **14** | "Lasso ra $w_j = 0 \implies$ thuộc tính $x_j$ độc lập với đầu ra $y$" | **SAI!** Có thể do đa cộng tuyến với thuộc tính khác, quan hệ phi tuyến, hoặc $\lambda$ lớn. | GK 20261 Q6 |
| **15** | "Support count là tỉ lệ giao dịch chứa $A$; thông tin giá ảnh hưởng Apriori" | **SAI!** **Support count** = **tổng số** giao dịch chứa $A$ (tỉ lệ là *Support*); Apriori chuẩn không dùng giá cả. | CK 20211 Q28, 20221 Q25, Q27, 20222 Q44 |
| **16** | "Trong bài toán đối ngẫu SVM, cần biết tọa độ từng $\mathbf{x}_i$; ràng buộc là đẳng thức" | **SAI!** Chỉ cần **tích vô hướng $\mathbf{x}_i^T\mathbf{x}_j$**; bài toán gốc dùng Lagrange cho **ràng buộc bất đẳng thức tuyến tính**. | CK 20211 Q40 |
| **17** | "k-NN học 1 hoặc nhiều mô hình tường minh; độ phức tạp không phụ thuộc số mẫu học" | **SAI!** k-NN là **lazy learning** (không học mô hình tường minh) và dự đoán phụ thuộc trực tiếp số mẫu học $N$. | CK 20242 Q27 |
| **18** | "ID3 dùng cho cả phân loại & hồi quy; Hold-out là tiền xử lý; Confusion matrix dùng cho hồi quy" | **SAI cả ba!** ID3 **chỉ phân loại**; Hold-out là **đánh giá mô hình**; Confusion matrix **chỉ phân loại**. | CK 20221 Q1, Q19, 20222 Q13, Q28, GK 20261 Q8, Q22, Q36 |

---

## 4. Checklist 5 Phút trước Giờ thi (17:30 ngày 06/01)

1. **Đọc kỹ 2 từ khóa chết người ở cuối câu hỏi:** Đề hỏi phát biểu **ĐÚNG** hay phát biểu **SAI**? Chọn **1 đáp án** (nút tròn) hay **nhiều đáp án** (ô vuông)? *(Đề HUST IT3190 cực hay ra câu "Chọn các phát biểu SAI" về SVM, MAP, K-means, Random Forest, Ridge!)*
2. **Kiểm tra máy tính cầm tay (Casio fx-580VN X / tương đương):**
   - Bật chế độ thống kê `MODE 6` (Statistics) để kiểm nhanh $\bar{x}, \sum x_i, \sum x_i^2, \sum x_i y_i, \hat{\sigma}_{\text{MLE}}$ (**chú ý lấy $\sigma_x$ chia $N$, KHÔNG lấy $s_x$ chia $N-1$!**).
   - Bật `MODE 9` (Equation) giải hệ $2\times 2$ cho OLS & Ridge trong 10 giây; tính Loss tối ưu bằng mẹo $\sum y_i^2 - (m^{\ast}\sum x_i y_i + n^{\ast}\sum y_i)$.
3. **Check nhanh các con số hay ra lại nguyên bản trong đề HUST:**
   - K-means với $A(0,2), B(0,1), C(1,0)$, khởi tạo $A, B$ $\implies$ hội tụ tại **$A$ và trung điểm $BC = (0.5, 0.5)$**.
   - 7-NN truy vấn $(1,1)$ với bảng 8 điểm quen thuộc $\implies$ 4 điểm $c_2$, 3 điểm $c_1$ $\implies$ $\mathbf{c_2}$.
   - ID3 chọn nút gốc `Age` vs `Income` (10 mẫu: 6 Yes, 4 No) $\implies$ $IG(\text{Income}) \approx 0.610 > IG(\text{Age}) \approx 0.171$ $\implies$ **`Income`**.
   - Khoảng cách Euclid $X(1,7), Y(4,3)$ $\implies$ $\sqrt{3^2+4^2} = \mathbf{5}$.
   - Confusion Matrix $(6954, 46 / 412, 2588)$ $\implies$ $\text{Accuracy} = \mathbf{(6954 + 2588)/10000}$.
4. **Quy tắc kiểm tra cuối khi gặp bài tính tay:**
   - **k-NN:** Đọc kỹ khoảng cách là **Manhattan** hay **Euclidean** và giá trị $k$.
   - **Ridge:** Mặc định đề HUST phạt **cả $m$ lẫn $n$** ($\lambda I$ vào cả 2 phần tử đường chéo chính).
   - **Apriori:** Kiểm tra kỹ đề hỏi **Support count** (số nguyên) hay **Support** (phân số/tỉ lệ), và cắt tỉa theo tập con không phổ biến trước.
   - **Điền số tự luận Moodle:** Làm tròn đúng số chữ số thập phân đề yêu cầu (thường 3 chữ số, dùng dấu chấm `.` theo chuẩn Moodle).
