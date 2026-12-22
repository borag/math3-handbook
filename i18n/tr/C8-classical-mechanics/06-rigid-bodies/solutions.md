---
title: "Çözümler"
source: content/C8-classical-mechanics/06-rigid-bodies/solutions.md
source_hash: "b570c08d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:rigb-opening
1. Konum, çubuğun yönü, yani bir birim vektördür. Demek ki $Q = S^2$'dir. Çubuğun kendi etrafındaki bir dönüşü hiçbir noktayı oynatmaz.
2. $R$ matrisi $R(\mathbf{e}_3, \pi/2)$'dir. Noktanın uzay bileşenleri $R\mathbf{b} = \mathbf{e}_2 + 2\mathbf{e}_3 = (0, 1, 2)$'dir. $\mathbf{e}_1$'in cisim bileşenleri $R^{\mathsf T}\mathbf{e}_1 = -\mathbf{e}_2$'dir.
3. $R\mathbf{e}_3 = \mathbf{e}_3$'tür, dolayısıyla $\theta = 0$'dır. O zaman $R = R(\mathbf{e}_3, \varphi + \psi)$'dir ve $2\pi$ modülünde $\varphi + \psi = \pi/2$ olan bütün çiftler $R$'yi verir. Dönme $C_+$ çemberi üzerindedir.
:::

::: answer chk:rigb-angular-velocity
1. $P = R(\mathbf{e}_3, t)$ ve $S = R(\mathbf{e}_1, t)$ olsun. O zaman $R'R^{\mathsf T} = \hat{\mathbf{e}}_3 + P\hat{\mathbf{e}}_1P^{\mathsf T}$'dir, dolayısıyla $\boldsymbol{\Omega}_s = \mathbf{e}_3 + P\mathbf{e}_1 = (\cos t, \sin t, 1)$'dir. Cisimde $\boldsymbol{\Omega} = S^{\mathsf T}\mathbf{e}_3 + \mathbf{e}_1 = (1, \sin t, \cos t)$'dir. $t = 0$'da ikisi de $(1, 0, 1)$'dir. $t = \pi/2$'de $\boldsymbol{\Omega}_s = (0, 1, 1)$ ve $\boldsymbol{\Omega} = (1, 1, 0)$'dır.
2. $(BR)^{\mathsf T}(BR)' = R^{\mathsf T}R'$'dür, dolayısıyla $\boldsymbol{\Omega}$ değişmez. $\boldsymbol{\Omega}_s$ ise $BR\boldsymbol{\Omega} = B\boldsymbol{\Omega}_s$ olur.
3. $\theta' = 0$ ve $\psi' = 0$ ile @eq:rigb-euler-omega, sabit $\psi$ ile $\varphi'(\sin\theta\sin\psi, \sin\theta\cos\psi, \cos\theta)$ verir. $\varphi' \ne 0$ ise birinci bileşen ancak ve ancak $\sin\theta\sin\psi = 0$ olduğunda, ikincisi ancak ve ancak $\sin\theta\cos\psi = 0$ olduğunda, üçüncüsü de ancak ve ancak $\theta = \pi/2$ olduğunda her $t$ için sıfırdır. Genel olarak hiçbiri sıfır değildir.
:::

::: answer chk:rigb-inertia
1. Köşeler $(\pm d, \pm d, 0)$ ve her kütle $m$ olsun. O zaman $\sum m b_1^2 = \sum mb_2^2 = 4md^2$ ve $\sum mb_1b_2 = 0$'dır. Demek ki $I_1 = I_2 = 4md^2$ ve $I_3 = 8md^2$'dir. Karenin kendi düzlemindeki bir dönüşü ne $\mathbb{I}$'yı ne de sonucu değiştirir, çünkü $\mathbb{I}$ bu düzlemde birim matrisin bir katıdır.
2. Kütlesi $\mathbf{0}$'dan geçen bir doğru üzerinde bulunanlar için. Bu, tek başına bir noktayı da kapsar.
3. Kütle merkezinden geçen eksen etrafında $5 - 2 \cdot 1^2 = 3$'tür. $2$ uzaklığında $3 + 2 \cdot 2^2 = 11$'dir.
:::

::: answer chk:rigb-euler
1. Bütün sağ taraflar $0$'dır, dolayısıyla $\boldsymbol{\Omega}$ sabittir. @prop:rigb-stationary gereğince cisim sabit bir eksen etrafında düzgün döner ve her eksen olanaklıdır.
2. $\Omega_1\Omega_1' = -\Omega_1\Omega_2\Omega_3 < 0$, $2\Omega_2\Omega_2' = 2\Omega_1\Omega_2\Omega_3 > 0$ ve $3\Omega_3\Omega_3' = -\Omega_1\Omega_2\Omega_3 < 0$'dır. Demek ki yalnızca $\lvert\Omega_2\rvert$ büyür.
3. Cisim. $\boldsymbol{\Omega}_s = R\boldsymbol{\Omega}$ vektörü yaklaşık olarak aynıdır, $\boldsymbol{\Omega}$'nın ise işareti terstir. Demek ki $R\mathbf{e}_2$, $\mathbf{M}_s$'nin yönünün yakınından zıt yönün yakınına dönmüştür.
:::

::: answer chk:rigb-euler-poinsot
1. @eq:rigb-box gereğince $1$, $2$ ve $3$ kenarları boyunca olan eksenler için momentler $13$, $10$ ve $5$ ile orantılıdır. Ortadaki, $2$ kenarına aittir.
2. Denklem $\frac12M_1^2 = \frac16M_3^2$'dir, dolayısıyla $M_3 = \pm\sqrt3M_1$'dir. Düzlemler birinci eksenle $\pm60°$ açı yapar ve aralarındaki açı $60°$'dir.
3. Değme noktası, işaret $\pm$ olmak üzere, $\mathcal{E}$'nin bir asal ekseninin ucudur. Bu nokta hem cisimde hem uzayda sabittir ve elipsoit, bu noktadan ve merkezden geçen doğru etrafında döner.
:::

::: answer chk:rigb-quadrature
1. $2E = 6$ ve $\lvert\mathbf{M}\rvert^2 = 14$'tür. Demek ki $A^2 = (18 - 14)/2 = 2$ ve $B^2 = (14 - 6)/2 = 4$'tür. $A < B$ olduğundan $\Omega_2$, $\Omega_1 = 0$ olan $\pm\sqrt2$'de geri döner ve $\Omega_3$ hiçbir zaman sıfır olmaz.
2. Şimdi $2E = 2 + 3\varepsilon^2$ ve $\lvert\mathbf{M}\rvert^2 = 4 + 9\varepsilon^2$'dir, dolayısıyla $A^2 = 1$ ve $B^2 = 1 + 3\varepsilon^2$'dir. Demek ki $B$ daha büyüktür, $\Omega_3$ işaretini korur ve polhod üçüncü eksenin etrafını dolaşır.
3. Kararsız şu demektir: eksenden belirli bir uzaklığa, eksene istediğimiz kadar yakından başlayan çözümler ulaşır. Bu, süre hakkında hiçbir şey söylemez. Süre $\ln(1/\varepsilon)$ gibi büyür ve $\varepsilon = 0$'da cisim eksenden hiç ayrılmaz.
:::

::: answer chk:rigb-top
1. Şimdi $M_z = -3\cos60° = -\frac32$ ve $\varphi' = (M_z - M_3\cos\theta)/\sin^2\theta = -3(\frac12 - \cos\theta)/\sin^2\theta$'dır. $\theta > 60°$ için bu negatiftir. Demek ki nütasyon aynıdır, presesyon ise öbür yöndedir.
2. Hayır. Burada başlangıçta $\varphi' = 0$ ve $I_1\theta'' = mgl > 0$'dır, dolayısıyla eksen önce düşer. Eksenin yatay kalması için $M_3\varphi' = mgl$ gerekir.
3. $1$ çarpanıyla. Bütün momentler ve $m$ iki katına çıkar, dolayısıyla $I_3^2\Omega_3^2 = 4I_1mgl$'nin iki tarafı da $4$ katına çıkar.
:::

::: answer chk:rigb-computing
1. $\boldsymbol{\Omega}$ cisim bileşenlerini tuttuğundan $R' = R\hat{\boldsymbol{\Omega}}$'da $\hat{\boldsymbol{\Omega}}$ sağdadır. Uzaydaki bileşenlerle $e^{h\hat{\boldsymbol{\Omega}}_s}$ çarpanı solda dururdu.
2. $r = \pi$, $q_{k+1} = \cos\frac\pi2 + \sin\frac\pi2\,\mathbf{e}_3 = \mathbf{e}_3$ verir. @thm:lgp-su2-so3 gereğince bu, $R(\mathbf{e}_3, \pi)$, yani bir yarım turdur.
3. Hayır. İki test, $\boldsymbol{\Omega}(100)$'ün doğru polhodun yakınında olduğunu söyler. Nokta yine de eğri üzerinde ileride ya da geride olabilir.
:::

## Alıştırmalar

::: solution exr:rigb-rod
Uçtan $\int b_3^2 = \frac ml\int_0^lz^2\,dz = \frac13ml^2$'dir. Demek ki $I_1 = I_2 = \frac13ml^2$ ve $I_3 = 0$'dır. Merkez etrafında $I_1 = \frac{1}{12}ml^2$'dir. Kütle merkezinin uçtan uzaklığı $l/2$'dir ve @prop:rigb-parallel-axis, $I_1$ ve $I_2$'ye $m(l/2)^2 = \frac14ml^2$ ekler. $\mathbf{a}$, $\mathbf{e}_3$'e paralel olduğundan $I_3$'e hiçbir şey eklemez. $\frac{1}{12} + \frac14 = \frac13$ toplamı uyuşur.
:::

::: solution exr:rigb-cube
Merkez etrafında $\mathbb{I}_c = \frac16ma^2I$'dır. Köşeden bakıldığında kütle merkezi $\mathbf{a} = \frac a2(1, 1, 1)$'dedir, dolayısıyla $\lvert\mathbf{a}\rvert^2 = \frac34a^2$ ve $J$ birlerden oluşan matris olmak üzere $\mathbf{a}\mathbf{a}^{\mathsf T} = \frac14a^2J$'dir. @eq:rigb-parallel-axis gereğince
$$ \mathbb{I} = ma^2\Bigl(\bigl(\tfrac16 + \tfrac34\bigr)I - \tfrac14J\Bigr) = ma^2\begin{pmatrix} \frac23 & -\frac14 & -\frac14 \\ -\frac14 & \frac23 & -\frac14 \\ -\frac14 & -\frac14 & \frac23 \end{pmatrix} . $$
$J$ matrisinin özdeğeri $(1, 1, 1)$ köşegeni üzerinde $3$, ona dik düzlem üzerinde $0$'dır. Demek ki köşegen, momenti $ma^2(\frac{11}{12} - \frac34) = \frac16ma^2$ olan bir asal eksendir ve öbür iki moment $\frac{11}{12}ma^2$'dir. Köşegen kütle merkezinden geçer, dolayısıyla momenti @ex:rigb-rod-box-cube örneğindekidir.
:::

::: solution exr:rigb-disk
Yoğunluk $m/(\pi r^2)$'dir. Demek ki $I_3 = \frac{m}{\pi r^2}\int_0^r2\pi t \cdot t^2\,dt = \frac12mr^2$'dir. Simetri gereğince $I_1 = I_2$, @prop:rigb-triangle gereğince de $I_1 + I_2 = I_3$'tür. Demek ki $I_1 = I_2 = \frac14mr^2$'dir.

Kenardaki noktanın merkezden uzaklığı $r$'dir ve $\mathbf{a}$ vektörü çap boyuncadır. Dik eksen için $\frac12mr^2 + mr^2 = \frac32mr^2$ olur. Teğetin, ona paralel çaptan uzaklığı $r$'dir, dolayısıyla momenti $\frac14mr^2 + mr^2 = \frac54mr^2$'dir. Çap merkezden geçer ve momenti $\frac14mr^2$ olarak kalır. Düz bir cisim için toplam kuralı yine geçerlidir: $\frac54 + \frac14 = \frac32$.
:::

::: solution exr:rigb-wobble
Disk düzdür, dolayısıyla $I_3 = I_1 + I_2 = 2I_1$'dir. Eksen, $\mathbf{M}_s$'nin etrafını $\lvert\mathbf{M}\rvert/I_1$ hızıyla dolaşır. Küçük bir hata için $\lvert\mathbf{M}\rvert \approx I_3\Omega_3$'tür, dolayısıyla hız yaklaşık $I_3\Omega_3/I_1 = 2\Omega_3$'tür. Uzaydaki yalpalama, diskin dönmesinin yaklaşık iki katı hızdadır. $M_1 = I_1\Omega_1$ ve $M_2 = I_1\Omega_2$ olduğundan hızın kesin değeri $\sqrt{4\Omega_3^2 + \Omega_1^2 + \Omega_2^2}$'dir.
:::

::: solution exr:rigb-konig
$\mathbf{x}_i' = \mathbf{y}' + R(\boldsymbol{\Omega} \times \mathbf{b}_i)$'dir. $\frac12\sum_im_i\lvert\mathbf{x}_i'\rvert^2$'de karma terim $\mathbf{y}' \cdot R(\boldsymbol{\Omega} \times \sum_im_i\mathbf{b}_i) = 0$'dır. İki kare $\frac12m\lvert\mathbf{y}'\rvert^2$ ve $\frac12\mathbb{I}\boldsymbol{\Omega} \cdot \boldsymbol{\Omega}$ verir. Potansiyel enerji $\sum_im_ig\,(\mathbf{x}_i)_3 = mg\,y_3 + g\,(R\sum_im_i\mathbf{b}_i)_3 = mg\,y_3$'tür.

Konfigürasyon uzayı $\mathbb{R}^3 \times SO(3)$'tür ve $L$, $(\mathbf{y}, \mathbf{y}')$'nün bir fonksiyonu ile $(R, R')$'nün bir fonksiyonunun toplamıdır. Demek ki Lagrange denklemleri ayrılır. Kütle merkezi bir noktanın düştüğü gibi düşer, $R$ ise sabit noktası kütle merkezinde olan serbest bir cisim gibi hareket eder. Hava burada göz ardı edilmiştir.
:::

::: solution exr:rigb-angular-velocity
$R^{\mathsf T}R = I$'nın türevini alın. Bu, $R'^{\mathsf T}R + R^{\mathsf T}R' = 0$, yani $(R^{\mathsf T}R')^{\mathsf T} = -R^{\mathsf T}R'$ verir. Aynı yolla $RR^{\mathsf T} = I$, $R'R^{\mathsf T}$'nin çarpık simetrik olduğunu gösterir. @prop:lgp-so3-cross gereğince her çarpık simetrik matris, tam olarak bir $\mathbf{w}$ için $\hat{\mathbf{w}}$'dir. Demek ki $R^{\mathsf T}R' = \hat{\boldsymbol{\Omega}}$ olan tam olarak bir $\boldsymbol{\Omega}$ ve $R'R^{\mathsf T} = \hat{\boldsymbol{\Omega}}_s$ olan tam olarak bir $\boldsymbol{\Omega}_s$ vardır. $R$ ile çarpın ve $R' = R\hat{\boldsymbol{\Omega}} = \hat{\boldsymbol{\Omega}}_sR$ elde edin. @eq:rigb-cross-rotation gereğince her $\mathbf{x}$ için
$$ \hat{\boldsymbol{\Omega}}_s\mathbf{x} = R\hat{\boldsymbol{\Omega}}R^{\mathsf T}\mathbf{x} = R(\boldsymbol{\Omega} \times R^{\mathsf T}\mathbf{x}) = (R\boldsymbol{\Omega}) \times \mathbf{x} . $$
Demek ki $\boldsymbol{\Omega}_s = R\boldsymbol{\Omega}$'dır.

Şimdi verilen bir $\boldsymbol{\Omega}(t)$ ile $R' = R\hat{\boldsymbol{\Omega}}$ ve $P = RR^{\mathsf T}$ olsun. O zaman $P' = R\hat{\boldsymbol{\Omega}}R^{\mathsf T} + R\hat{\boldsymbol{\Omega}}^{\mathsf T}R^{\mathsf T} = 0$'dır. Demek ki $P$, $P(0) = I$ değerini korur ve $R(t)$ ortogonaldir. Determinantı $\pm1$'dir, süreklidir ve $t = 0$'da $1$'dir. Demek ki $R(t) \in SO(3)$'tür.
:::

::: solution exr:rigb-triangle
Asal eksenlerde $J_k = \sum_im_i(\mathbf{b}_i)_k^2 \ge 0$ koyun. @eq:rigb-inertia gereğince $I_1 = J_2 + J_3$, $I_2 = J_3 + J_1$ ve $I_3 = J_1 + J_2$'dir. Demek ki $I_1 + I_2 - I_3 = 2J_3 \ge 0$'dır ve bu, ancak ve ancak her $i$ için $(\mathbf{b}_i)_3 = 0$ ise $0$'dır. Öbür iki eşitsizlik aynı yolla çıkar.

Pozitif $I_1, I_2, I_3$ sayıları eşitsizlikleri sağlasın. $J_1 = \frac12(I_2 + I_3 - I_1) \ge 0$ koyun; $J_2, J_3$'ü de aynı yolla tanımlayın. $k = 1, 2, 3$ olmak üzere $\pm\sqrt{J_k}\,\mathbf{e}_k$'de, kütlesi $\frac12$ olan altı nokta alın. $\sum m_i(\mathbf{b}_i)_j(\mathbf{b}_i)_k$ karma toplamları $0$'dır ve $\sum m_i(\mathbf{b}_i)_k^2 = J_k$'dir. Demek ki asal momentler $J_2 + J_3 = I_1$'dir, $I_2$ ve $I_3$ de aynı yolla. En çok bir $J_k$ $0$'dır, çünkü iki sıfır bir momenti $0$ yapardı. Demek ki noktalar bir doğru üzerinde değildir ve sistem bir katı cisimdir.
:::

::: solution exr:rigb-integrals
@eq:rigb-euler gereğince $\mathbf{M}'$, $\mathbf{M}$'ye ve $\boldsymbol{\Omega}$'ya diktir. Demek ki $(\lvert\mathbf{M}\rvert^2)' = 2\mathbf{M} \cdot \mathbf{M}' = 0$'dır. $\mathbb{I}$ sabit ve simetrik olduğundan $(2E)' = (\mathbf{M} \cdot \boldsymbol{\Omega})' = 2\,\boldsymbol{\Omega} \cdot \mathbf{M}' = 0$'dır. Asal eksenlerde iki fonksiyon @eq:rigb-integrals içindekilerdir.

Bütün çözümler bütün zamanlar için vardır: $I_1, I_2, I_3 > 0$ olduğundan $\{I_1\Omega_1^2 + I_2\Omega_2^2 + I_3\Omega_3^2 = 2E\}$ kümesi bir elipsoit ya da bir noktadır, dolayısıyla kompakttır ve bir çözüm onun içinde kalır. @thm:exu-blowup gereğince çözümün maksimal aralığı $\mathbb{R}$'dir.
:::

::: solution exr:rigb-stationary
$\mathbb{I}$ tersinir olduğundan $\boldsymbol{\Omega}$, ancak ve ancak $\mathbf{M} \times \boldsymbol{\Omega} = \mathbf{0}$ ise sabittir. $\boldsymbol{\Omega} \ne \mathbf{0}$ için bu, bir $\lambda$ sayısıyla $\mathbb{I}\boldsymbol{\Omega} = \lambda\boldsymbol{\Omega}$ demektir. Demek ki $\boldsymbol{\Omega}$ bir özvektördür ve bir asal eksen üzerindedir. İki moment eşitse düzlemlerinin bütün yönleri, üçü de eşitse her yön asal eksendir.

Sabit $\boldsymbol{\Omega}$ ile $R' = R\hat{\boldsymbol{\Omega}}$'nın çözümü $R(t) = R(0)e^{t\hat{\boldsymbol{\Omega}}}$'dır. $\boldsymbol{\Omega}$ vektörü cisimde sabittir. Uzayda, $\hat{\boldsymbol{\Omega}}\boldsymbol{\Omega} = \mathbf{0}$ olduğundan, $\boldsymbol{\Omega}_s = R(t)\boldsymbol{\Omega} = R(0)e^{t\hat{\boldsymbol{\Omega}}}\boldsymbol{\Omega} = R(0)\boldsymbol{\Omega}$'dır. Demek ki eksen uzayda sabittir ve $\lvert\boldsymbol{\Omega}\rvert$ hızı sabittir.
:::

::: solution exr:rigb-precession
$S(t)$ sağ taraftaki çarpım ve $\alpha = \lvert\mathbf{M}\rvert/I_1$ olsun. O zaman $S(0) = R(0)$'dır. Çarpım kuralı ve @eq:rigb-cross-rotation gereğince
$$ S'S^{\mathsf T} = \alpha\hat{\mathbf{m}} - \kappa\,\hat{\mathbf{d}} , \qquad \mathbf{d} = S\mathbf{e}_3 , $$
çünkü üçüncü çarpan $\mathbf{e}_3$ etrafındaki dönmelerle değişmelidir ve $\mathbf{e}_3$'ü sabit bırakır. Demek ki $S$'nin uzaydaki açısal hızı $\mathbf{M}_s/I_1 - \kappa\,S\mathbf{e}_3$'tür. @ex:rigb-symmetric gereğince $R$ hareketi, $\mathbf{w} = \mathbf{M}_s/I_1 - \kappa\,R\mathbf{e}_3$ olmak üzere aynı $R' = \hat{\mathbf{w}}R$ denklemini çözer. Sağ taraf $R$'nin pürüzsüz bir fonksiyonudur, dolayısıyla çözümlerin biricikliği gereğince $S = R$'dir.

Eksen $R(t)\mathbf{e}_3 = R(\mathbf{m}, \alpha t)R(0)\mathbf{e}_3$'tür. $\mathbf{m}$ etrafındaki, açısı $\vartheta$ olan koni üzerinde hareket eder; burada $\cos\vartheta = \mathbf{m} \cdot R\mathbf{e}_3 = M_3/\lvert\mathbf{M}\rvert$'dir. Eksen, ancak ve ancak $\mathbf{M}_s$'ye paralel olduğunda, yani $\Omega_1 = \Omega_2 = 0$ olduğunda hareketsiz durur. $I_1 = I_2 = I_3$ ise $\kappa = 0$'dır ve koordinatların ekseni yine de sabit dönme ekseni etrafındaki bir koni üzerinde hareket eder.
:::

::: solution exr:rigb-flip-time
`FlipTimes` fonksiyonu $10^{-3}$ büyüklüğünde adımlar atar ve $\Omega_2'= \Omega_3\Omega_1 = 0$ olan yerlerde, $\Omega_3$'ün işaret değişimlerini arar. $28.7314$, $57.4628$ ve $86.1943$'ü bulur. @eq:rigb-flip-example formülü $T_f = 28.731424$ verir ve $K$'yi aritmetik-geometrik ortalama hesaplar. Demek ki anlar, $10^{-4}$ duyarlıkla, $T_f, 2T_f, 3T_f$'dir.

$(2 \cdot 10^{-3}, 2, 0)$ başlangıcıyla bütün süreler yarıya iner: ilki $14.3657$'dir. $\boldsymbol{\Omega}(t)$ Euler denklemlerini çözüyorsa $\lambda\boldsymbol{\Omega}(\lambda t)$ de çözer, çünkü sağ taraf $2$'nci dereceden homojendir. Demek ki takladan önceki tur sayısı, kitabı ne kadar hızlı attığınıza bağlı değildir.
:::

::: solution exr:rigb-lean
İlk iki olgu, iki grubun, adı verilen iki teoremdeki biçimiyle tanımlarıdır. Üçüncüsü için: $R^{\mathsf T}A$'nın devriği $A^{\mathsf T}R$'dir ve ikisinin toplamı sıfırdır.

```lean
example (R : Matrix (Fin 3) (Fin 3) ℝ) (h : R ∈ Matrix.orthogonalGroup (Fin 3) ℝ) :
    R.transpose * R = 1 := by
  exact (Matrix.mem_orthogonalGroup_iff' _ _).mp h

example (R : Matrix (Fin 3) (Fin 3) ℝ)
    (h : R ∈ Matrix.specialOrthogonalGroup (Fin 3) ℝ) : R.det = 1 :=
  (Matrix.mem_specialOrthogonalGroup_iff.mp h).2

example (R A : Matrix (Fin 3) (Fin 3) ℝ)
    (h : A.transpose * R + R.transpose * A = 0) :
    (R.transpose * A).transpose = -(R.transpose * A) := by
  rw [Matrix.transpose_mul, Matrix.transpose_transpose]
  exact eq_neg_of_add_eq_zero_left h
```
:::

::: solution exr:rigb-torque
$\mathbf{x}_i = R\mathbf{b}_i$ konum olsun. Her $\mathbf{w} \in \mathbb{R}^3$ için $SO(3)$'teki $e^{s\hat{\mathbf{w}}}R$ eğrisi noktaları $s = 0$'da $\mathbf{w} \times \mathbf{x}_i$ hız vektörleriyle hareket ettirir. Demek ki $(\mathbf{w} \times \mathbf{x}_i)_i$ bir sanal yer değiştirmedir. D'Alembert ilkesi @eq:lagm-dalembert şunu söyler:
$$ 0 = \sum_i(m_i\mathbf{x}_i'' - \mathbf{F}_i) \cdot (\mathbf{w} \times \mathbf{x}_i) = \mathbf{w} \cdot \sum_i\mathbf{x}_i \times (m_i\mathbf{x}_i'' - \mathbf{F}_i) . $$
Bu her $\mathbf{w}$ için geçerlidir, dolayısıyla $\sum_im_i\mathbf{x}_i \times \mathbf{x}_i'' = \sum_i\mathbf{x}_i \times \mathbf{F}_i$'dir. $\mathbf{x}_i' \times \mathbf{x}_i' = \mathbf{0}$ olduğundan sol taraf $\mathbf{M}_s'$'dür. Bu, birinci formüldür.

$\mathbf{M}_s = R\mathbf{M}$ ile $R(\mathbf{M}' + \boldsymbol{\Omega} \times \mathbf{M}) = \mathbf{M}_s'$ elde ederiz. $R^{\mathsf T}$ ile çarpın: $\mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega} + \mathbf{N}$. Serbest bir cisim için $\mathbf{F}_i = \mathbf{0}$'dır. O zaman $\mathbf{M}_s$ sabittir ve $\mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega}$'dır.
:::

::: solution exr:rigb-lagrange-so3
1. Haritada, $\partial_s\partial_tq = \partial_t\partial_sq = V'$ olduğundan, $\partial_sL = \frac{\partial L}{\partial q}V + \frac{\partial L}{\partial v}V'$'dür. Çarpım kuralı $\frac{d}{dt}\bigl(\frac{\partial L}{\partial v}V\bigr) = \bigl(\frac{d}{dt}\frac{\partial L}{\partial v}\bigr)V + \frac{\partial L}{\partial v}V'$ verir. Fark $\bigl(\frac{d}{dt}\frac{\partial L}{\partial v} - \frac{\partial L}{\partial q}\bigr)V$'dir. Her pürüzsüz $V(t)$, $q + sV$ ailesi için ortaya çıkar. Demek ki fark, ancak ve ancak Lagrange denklemleri geçerliyse bütün $V$'ler için $0$'dır.
2. $\partial_tR = R\hat{\boldsymbol{\Omega}}$ ve $\partial_sR = R\hat{\boldsymbol{\eta}}$'dan $\partial_s\partial_tR = R(\hat{\boldsymbol{\eta}}\hat{\boldsymbol{\Omega}} + \partial_s\hat{\boldsymbol{\Omega}})$ ve $\partial_t\partial_sR = R(\hat{\boldsymbol{\Omega}}\hat{\boldsymbol{\eta}} + \partial_t\hat{\boldsymbol{\eta}})$ elde ederiz. Bunlar eşittir, dolayısıyla $\partial_s\hat{\boldsymbol{\Omega}} = \partial_t\hat{\boldsymbol{\eta}} + [\hat{\boldsymbol{\Omega}}, \hat{\boldsymbol{\eta}}]$'dır. @prop:lgp-so3-cross gereğince parantez, $\boldsymbol{\Omega} \times \boldsymbol{\eta}$'nın matrisidir.
3. $\frac{\partial L}{\partial v}V$ sayısı, $L$'nin $V = R\hat{\boldsymbol{\eta}}$ hız yönündeki türevidir ve @thm:rigb-euler-equations teoreminin ispatındaki gibi $\mathbf{M} \cdot \boldsymbol{\eta}$'dır. 2\. madde gereğince $\partial_sL = \mathbf{M} \cdot \partial_s\boldsymbol{\Omega} = \mathbf{M} \cdot \boldsymbol{\eta}' + \mathbf{M} \cdot (\boldsymbol{\Omega} \times \boldsymbol{\eta})$'dır ve son terim $(\mathbf{M} \times \boldsymbol{\Omega}) \cdot \boldsymbol{\eta}$'dır. Demek ki 1. maddenin koşulu şudur:
$$ \mathbf{M}' \cdot \boldsymbol{\eta} + \mathbf{M} \cdot \boldsymbol{\eta}' = \mathbf{M} \cdot \boldsymbol{\eta}' + (\mathbf{M} \times \boldsymbol{\Omega}) \cdot \boldsymbol{\eta} . $$
Bu, ancak ve ancak $\mathbf{M}' = \mathbf{M} \times \boldsymbol{\Omega}$ ise her $\boldsymbol{\eta}(t)$ için geçerlidir. Haritadan çıkan bir eğri kısa parçalara bölünür. Her parça bir harita içindedir ve koşul bir $t$ anı hakkındadır.
:::

::: solution exr:rigb-stability
1. $F = 2I_3E - \lvert\mathbf{M}\rvert^2 = I_1(I_3 - I_1)\Omega_1^2 + I_2(I_3 - I_2)\Omega_2^2$ sayısı sabittir. İki katsayı da pozitiftir. $k_-$ bunların küçüğü, $k_+$ büyüğü olsun. O zaman
$$ k_-(\Omega_1^2 + \Omega_2^2) \le F = F(0) \le k_+(\Omega_1(0)^2 + \Omega_2(0)^2) , $$
dolayısıyla $C = k_+/k_-$'dir. Enerji sabittir, dolayısıyla $\Omega_1$ ve $\Omega_2$ küçük kalırsa $\Omega_3^2$, $\Omega_3(0)^2$'nin yakınında kalır ve $\Omega_3(0)$, $c \ne 0$'a yakın olduğunda $\Omega_3$ işaretini değiştiremez. Demek ki $(0, 0, c)$ kararlıdır, $I_1 = I_2$ için de.
2. $\vartheta$ açı olsun. Cisimde $\mathbf{M}_s$'nin bileşenleri $\mathbf{M}$, eksen ise $\mathbf{e}_3$'tür. Demek ki $\sin^2\vartheta = (I_1^2\Omega_1^2 + I_2^2\Omega_2^2)/\lvert\mathbf{M}\rvert^2$'dir. Payda sabittir. 1\. madde gereğince pay, $t = 0$'daki değerinin en çok $CI_2^2/I_1^2$ katıdır. Demek ki $\sin\vartheta$ küçük kalır. $\sin\vartheta < 1$ olduğunda $\cos\vartheta = I_3\Omega_3/\lvert\mathbf{M}\rvert$'nin işareti değişmez, dolayısıyla $\vartheta$'nın kendisi küçük kalır.
3. Birinci eksen etrafındaki dönmeler, katsayıları $I_2(I_2 - I_1)$ ve $I_3(I_3 - I_1)$ olan ve bunların ikisi de pozitif olan $\lvert\mathbf{M}\rvert^2 - 2I_1E$ fonksiyonu sayesinde kararlıdır. Öbür durağan dönmelerin ekseni, ikinci ve üçüncü eksenin düzlemindedir. $c \ne 0$ ile $\mathbf{p} = (0, c, 0)$ olsun; düzlemdeki her eksen ikinci eksen olarak alınabilir. $(\varepsilon, c, 0)$'dan başlayan çözümde $\Omega_1 = \varepsilon$ sabittir ve $(\Omega_2, \Omega_3)$, $\frac{I_1 - I_2}{I_2}\varepsilon \ne 0$ sabit hızıyla döner. Çözüm $(\varepsilon, -c, 0)$'a ulaşır. Demek ki bu dönmeler kararsızdır. $E$ sabit olduğundan $\mathbf{0}$ denge noktası kararlıdır.
:::

::: solution exr:rigb-sleeping-top
$\theta(0) = \theta_a$, $\theta'(0) = 0$, $M_3 = M_z = p$ koyun. @eq:rigb-top-rates gereğince $\varphi'(0) = p(1 - \cos\theta_a)/(I_1\sin^2\theta_a) = p/(I_1(1 + \cos\theta_a))$ sınırlıdır, dolayısıyla $\theta_a \to 0$ iken $\Omega_1^2 + \Omega_2^2 = \varphi'^2\sin^2\theta_a \to 0$'dır. Ayrıca $\Omega_3$ verilen hızdır. Demek ki bu başlangıçlar dik dönmeye istediğimiz kadar yaklaşır.

$w = \tan^2(\theta/2)$ olmak üzere @eq:rigb-sleeping-potential gereğince
$$ \frac{dU_{\mathrm{eff}}}{dw} = \frac{p^2}{2I_1} - \frac{2mgl}{(1 + w)^2} . $$
$p^2 < 4I_1mgl$ olduğundan bu, $w = 0$'da negatiftir ve $w$ ile birlikte büyür. $p \ne 0$ ise, $(1 + w_*)^2 = 4I_1mgl/p^2$ olan bir $w_* > 0$'da sıfır olur. $p = 0$ ise her zaman negatiftir ve $w_* = 1$ alırız. $\theta_* \in (0, \pi)$, $w_*$'ın açısı olsun. Bu açı $\theta_a$'ya bağlı değildir. O zaman $(0, \theta_*)$ üzerinde $U_{\mathrm{eff}}' < 0$'dır.

$\theta_a < \frac12\theta_*$ olsun. $\theta_a \le \theta \le \frac12\theta_*$ olduğu sürece $I_1\theta'' = -U_{\mathrm{eff}}'(\theta) \ge \eta$'dır; burada $\eta > 0$, $-U_{\mathrm{eff}}'$'nün $[\theta_a, \frac12\theta_*]$ üzerindeki minimumudur. Buradan $t > 0$ için $\theta'$ pozitiftir ve $\theta \ge \theta_a + \frac{\eta}{2I_1}t^2$'dir. Demek ki $\theta$, $\frac12\theta_*$'a sonlu bir sürede ulaşır. Orada $\lvert\boldsymbol{\gamma} - \mathbf{e}_3\rvert = 2\sin(\theta_*/4)$'tür ve bu büyüklük $\theta_a$'ya bağlı değildir. Demek ki dik dönme kararsızdır.
:::

::: solution exr:rigb-poinsot-cones
1. $\mathbb{I}\mathbf{w}$, $\mathcal{E}$'ye dik ve $\mathbb{I}\mathbf{w} \cdot \mathbf{w} = 1$ olduğundan $\mathbf{w}$'deki teğet düzlem $\{\mathbf{v} : \mathbb{I}\mathbf{w} \cdot \mathbf{v} = 1\}$'dir. $\mathbf{0}$'dan uzaklığı $1/\lvert\mathbb{I}\mathbf{w}\rvert$'dir. Polhod üzerinde bu uzaklık $\delta$'dır. Demek ki $\mathbb{I}\mathbf{w} \cdot \mathbf{w} = 1 = \delta^2\lvert\mathbb{I}\mathbf{w}\rvert^2$, yani $\sum_iI_iw_i^2 = \delta^2\sum_iI_i^2w_i^2$'dir. Koni budur.
2. Cisim, $\mathbf{0}$'dan polhodun noktalarına giden doğruların konisini taşır. Uzayda $\mathbf{0}$'dan herpolhodun noktalarına giden doğrular, sabit olan ikinci bir koni oluşturur. Her anda ikisi de $\boldsymbol{\Omega}_s$'nin doğrusunu içerir. Cismin bu doğru üzerindeki noktalarının hız vektörü $\mathbf{0}$'dır, dolayısıyla kayma yoktur. $\boldsymbol{\Omega}' \ne \mathbf{0}$ olduğunda iki koni orada teğettir. Bunu görmek için $\mathbf{x} = R\mathbf{w}$ değme noktası olsun. O zaman, $\boldsymbol{\Omega}$ ile $\mathbf{w}$ paralel olduğundan, $\mathbf{x}' = R(\mathbf{w}' + \boldsymbol{\Omega} \times \mathbf{w}) = R\mathbf{w}'$'dür. Demek ki iki eğrinin değme noktasındaki teğet vektörü aynıdır, hızı da aynıdır: iki eğrinin eşit uzunlukları değme noktasından eşit sürelerde geçer.
3. Burada $2E = 6$, $\lvert\mathbf{M}\rvert^2 = 14$ ve $\delta^2 = 6/14 = \frac37$'dir. $\mathbf{0}$'dan $\Pi$'ye inen dikmenin ayağının değme noktasından uzaklığı $\sqrt{\lvert\mathbf{w}\rvert^2 - \delta^2}$'dir. $x = \Omega_2^2$ ile @eq:rigb-eliminate, $\Omega_1^2 = 2 - x$ ve $\Omega_3^2 = \frac43 - \frac x3$ verir. Demek ki $\lvert\boldsymbol{\Omega}\rvert^2 = \frac{10}{3} - \frac x3$'tür ve $x$, $0$'dan $A^2 = 2$'ye kadar olan değerleri alır. Demek ki $\lvert\mathbf{w}\rvert^2 = \lvert\boldsymbol{\Omega}\rvert^2/6$, $\frac49$ ile $\frac59$ arasındadır. Halkanın yarıçapları $\sqrt{\frac49 - \frac37} = \sqrt{\frac1{63}} = 0.126$ ve $\sqrt{\frac59 - \frac37} = \sqrt{\frac8{63}} = 0.356$'dır. Herpolhod iki çembere de tekrar tekrar değer.
:::

::: solution exr:rigb-kovalevskaya
1. @eq:rigb-heavy denklemlerini $I_3$'e bölün ve $\boldsymbol{\gamma} \times \mathbf{e}_1 = (0, \gamma_3, -\gamma_2)$'yi kullanın. O zaman $2\Omega_1' = \Omega_2\Omega_3$, $2\Omega_2' = -\Omega_3\Omega_1 + \mu\gamma_3$ ve $\Omega_3' = -\mu\gamma_2$'dir. $\boldsymbol{\gamma}' = \boldsymbol{\gamma} \times \boldsymbol{\Omega}$ denklemi $\gamma_1' = \gamma_2\Omega_3 - \gamma_3\Omega_2$ ve $\gamma_2' = \gamma_3\Omega_1 - \gamma_1\Omega_3$ verir. Karmaşık biçimde
$$ 2z' = -i\Omega_3z + i\mu\gamma_3 , \qquad \zeta' = -i\Omega_3\zeta + i\gamma_3z . $$
2. $(z^2)' = 2zz' = -i\Omega_3z^2 + i\mu\gamma_3z$'dir. $\mu\zeta' = -i\Omega_3\mu\zeta + i\mu\gamma_3z$'yi çıkarın. $\gamma_3$'lü terimler birbirini götürür ve
$$ (z^2 - \mu\zeta)' = -i\Omega_3\,(z^2 - \mu\zeta) . $$
Demek ki, $\Omega_3$ gerçek olduğundan, $(\lvert z^2 - \mu\zeta\rvert^2)' = 2\operatorname{Re}\bigl(-i\Omega_3\lvert z^2 - \mu\zeta\rvert^2\bigr) = 0$'dır. $z^2 - \mu\zeta$'nın gerçek ve sanal kısımları, parantezlerdeki iki sayıdır.
3. `Heavy` fonksiyonu alandır, `Kovalevskaya` ise integraldir. $I = (2, 2, 1)$, $\mu = 1$, $\boldsymbol{\Omega} = (0.5, 0.3, 1.2)$, $\boldsymbol{\gamma} = (0.6, 0, 0.8)$ başlangıcı ve $10^{-3}$ adımı için değer $0.2836$'dır ve $100$ süresi boyunca $10^{-9}$'dan az değişir. $I_3 = 1.1$, aynı $mgl = 1$ ve aynı fonksiyonla $0.1$'den çok değişir, dolayısıyla $I_1 = 2I_3$ koşulu önemlidir. $E$, $M_z$ ve $\lvert\boldsymbol{\gamma}\rvert^2 = 1$ ile birlikte bu, dördüncü integraldir.
:::
