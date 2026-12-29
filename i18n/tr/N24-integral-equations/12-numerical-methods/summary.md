---
title: Özet
source: content/N24-integral-equations/12-numerical-methods/summary.md
source_hash: "e396033d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Nyström yöntemi, $u = g + Ku$ içindeki integralin yerine, düğümleri $x_j$ ve ağırlıkları $w_j$ olan bir kural koyar. Bir fonksiyon için $u_n = g + K_n u_n$ denklemi, düğümlerdeki değerler için bir doğrusal sistemle aynıdır ve denklemin kendisi $u_n$'yi bütün öteki noktalarda verir (@prop:nyst-system).
- $K_n$ operatörleri $K$'ye normda yakınsamaz (@prop:nyst-no-norm). Ama topluca kompakttırlar ve her $u$ için $K_n u \to Ku$'dur (@prop:nyst-collective). Demek ki $\lVert (K_n - K) K_n \rVert \to 0$'dır (@lem:nyst-product).
- $I - K$ birebirse $I - K_n$'nin büyük $n$ için, $n$'ye bağlı olmayan bir sınırla, sınırlı bir tersi vardır. Çözümün hatası en çok $C \lVert K_n u - Ku \rVert$, yani bir sabit çarpı kuralın tek bir fonksiyon üzerindeki hatasıdır (@thm:nyst-anselone).
- Yamuk kuralı $h^2$ mertebesinde ve $h$'nin kuvvetlerine göre bir açılımı olan bir hata, Simpson kuralı $h^4$, Gauss kuralı ise analitik veriler için $\rho^{-2n}$ verir (@thm:nyst-rates). Matrislerin determinantları $D(\lambda)$'ya kuralın hızıyla yakınsar (@thm:nyst-determinant).
- Kapalı bir eğri üzerinde en iyi basit kural eşit adımlardır. $|\operatorname{Im} t| < a$ şeridinde holomorf olan bir fonksiyon için hata en çok $\frac{4\pi M}{e^{aN} - 1}$'dir (@thm:nyst-periodic). Demek ki Dirichlet problemi için program $N$ ile orantılı sayıda basamak kazanır (@cor:nyst-closed-curve).
- Köşegen üzerinde logaritması olan bir çekirdek, özel ağırlıklı bir logaritmaya ve pürüzsüz bir kalana ayrılır (@prop:nyst-log-weights). Pürüzsüz veriler için hatalar, Symm denklemi için de, $\frac1n$'nin her kuvvetinden küçüktür (@thm:nyst-log-convergence).
- Çarpım integrasyonu $(t - s)^{-\alpha}$ çekirdeğini ele alır (@prop:nyst-product-integration). $t = 0$ yakınında ya da bir köşenin yakınında incelen ağlar tam hızı geri getirir (@ex:nyst-graded, @ex:nyst-square).
- Birim çembere $d$ uzaklığında düz toplamın hatası yaklaşık $e^{-dN}$'dir (@prop:nyst-close-example). Başka eğriler için, @eq:nyst-inner-width içindeki $a'$ genişliğiyle, yaklaşık $e^{-a'N}$'dir. Onu onarmak için bir sabit çıkarın, daha çok düğüm alın ya da güvenli uzaklıktaki bir merkezin çevresinde bir yerel açılım kullanın (@prop:nyst-local-expansion).
- Bir diskin dışında birçok yükün potansiyeli, toplam yük için bir logaritma artı kısa bir kuvvetler toplamıdır ve $c \ge 2$ için hatası en çok $A c^{-p}$'dir (@thm:nyst-multipole). Bu toplamların ötelemeleri (@lem:nyst-translations) ve bir kareler ağacı, noktalar düzgün dağılmışsa, $N$ toplamın hepsini $O \big( N (1 + \log \frac1\varepsilon) \big)$ işlemde verir (@thm:nyst-cost).
- $P_n v \to v$ olan izdüşümler ve kompakt bir $K$ için $\lVert (I - P_n) K \rVert$ normları 0'a yakınsar ve yöntemin hatası $\lVert u - P_n u \rVert$ büyüklüğündedir (@thm:nyst-projection).
- İkinci türden bir denklem için bir Krylov yönteminin artıkları her geometrik diziden daha hızlı azalır (@thm:nyst-krylov). Örneklerimizde adım sayısı $N$ ile büyümez (@ex:nyst-steps).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $K_n$ | bir kuralın $u \mapsto \sum_j w_j k(\cdot, x_j) u(x_j)$ operatörü | @sec:nyst-method |
| $L$ | Kısım 3 ve 4'te $(I - K)^{-1}$ tersi, Kısım 8'de ağacın son düzeyi | @sec:nyst-convergence |
| $\delta_n$ | $\lVert L \rVert \, \lVert (K_n - K) K_n \rVert$ sayısı | @sec:nyst-convergence |
| $h$ | yamuk kuralının adımı | @sec:nyst-rates |
| $D_n(\lambda)$ | $I - \lambda (w_j k(x_i, x_j))$ matrisinin determinantı | @sec:nyst-rates |
| $T_N$ | $T_N f$ olarak, $[0, 2\pi]$ üzerinde $N$ eşit adımlı kural | @sec:nyst-periodic |
| $a$, $a'$ | bir şeridin, çekirdek için ve bir noktadaki potansiyel için yarı genişliği | @sec:nyst-periodic |
| $\mathcal{T}_n$ | $n$. dereceden, $\sin nt$ içermeyen trigonometrik polinomlar | @sec:nyst-logarithm |
| $R_j(t)$ | logaritma için ağırlıklar | @sec:nyst-logarithm |
| $\Lambda$ | çekirdeği $-\frac{1}{4\pi} \log(4 \sin^2 \frac{t - s}{2})$ olan operatör | @sec:nyst-logarithm |
| $\Pi_m$ | bir ağın her aralığında doğrusal olan interpolasyon | @sec:nyst-logarithm |
| $S_N(z)$ | bir Cauchy integrali için $N$ eşit adımlı toplam | @sec:nyst-close |
| $a_l$ | bir yerel açılımın katsayıları | @sec:nyst-close |
| $Q$, $a_k$ | toplam yük ve bir çokkutup açılımının katsayıları | @sec:nyst-multipole |
| $A$ | yüklerin $\sum_j \lvert q_j \rvert$ toplamı | @sec:nyst-multipole |
| $c$ | uzaklığın yarıçapa oranı, uzak kareler için $2\sqrt2 - 1$ | @sec:nyst-multipole |
| $P_n$ | sonlu boyutlu bir uzay üzerine bir izdüşüm | @sec:nyst-projection |
| $\mathcal{K}_m$ | $g, Kg, \dots, K^{m-1} g$'nin gerdiği Krylov uzayı | @sec:nyst-projection |
