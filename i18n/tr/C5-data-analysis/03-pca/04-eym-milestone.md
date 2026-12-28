---
title: "Eckart-Young-Mirsky teoremi"
source: content/C5-data-analysis/03-pca/04-eym-milestone.md
source_hash: "db2c116d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

@prop:eym-reconstruction-error, ilk $k$ bileşenin veriyi $\lVert X_c - A_k \rVert_F$ hatasıyla yeniden oluşturduğunu söyler. A1, Frobenius normunda ve 2-normda rankı $k$ olan hiçbir matrisin daha iyi olmadığını ispatladı (@thm:eckart-young). Bu kısım aynı şeyi, nükleer norm gibi her üniter değişmez norm için ispatlar. Temel bileşenlerle yaklaşım, bu normlardan hangisinin seçildiğine bağlı değildir.

$A$, tekil değerleri $\sigma_1 \ge \dots \ge \sigma_\nu \ge 0$ olan gerçek bir $m \times n$ matris olsun; burada $\nu = \min(m, n)$'dir. Matrisin hangisi olduğu önemli olduğunda $\sigma(A) = (\sigma_1(A), \dots, \sigma_\nu(A))$ ve $i > \nu$ için $\sigma_i(A) = 0$ yazın. $A_k$, onun $k$ ranklı kesik tekil değer ayrışımı olsun (@eq:svdc-ak). Gerçek matrisler için üniter, ortogonal demektir. Dolayısıyla bir norm, bütün ortogonal $Q$ ve $Z$ için $\lVert Q A Z \rVert = \lVert A \rVert$ olduğunda [[unitarily-invariant-norm|üniter değişmezdir]] (@def:cond-unitarily-invariant). @def:cond-schatten tanımındaki Schatten ve Ky Fan normları buna örnektir.

## Simetrik ayar fonksiyonları

::: definition def:eym-symmetric-gauge (Simetrik ayar fonksiyonu)
Bir $\Phi : \mathbb{R}^\nu \to \mathbb{R}$ fonksiyonu bir normsa ve her $x$, her $P$ permütasyon matrisi ve köşegen elemanları $\pm 1$ olan her $D$ köşegen matrisi için $\Phi(Px) = \Phi(x)$ ve $\Phi(Dx) = \Phi(x)$ ise ona bir **simetrik ayar fonksiyonu** (symmetric gauge function) denir.
:::

::: lean def:eym-symmetric-gauge
:::

Vektörlerin $p$-normları, $1 \le p \le \infty$ için, simetrik ayar fonksiyonlarıdır. En büyük $j$ tane $\lvert x_i \rvert$'nin toplamı da öyledir. $\mathbb{R}^2$ üzerindeki $\lvert x_1 \rvert + 2 \lvert x_2 \rvert$ normu ise öyle değildir, çünkü elemanların yer değiştirmesi onu değiştirir. @fig:eym-gauge üç birim yuvar çizer.

::: figure fig:eym-gauge {fig=c5-eym-gauge width=0.55}
Üç simetrik ayar fonksiyonunun düzlemdeki $\{ x : \Phi(x) \le 1 \}$ birim yuvarları: 1-norm (eşkenar dörtgen), 2-norm (çember) ve maksimum norm (kare). Bunlar $2 \times 2$ matrislerin nükleer, Frobenius ve spektral normlarına aittir. Her yuvar eksenlere ve köşegenlere göre simetriktir. $y = (0.8, 0.6)$ noktası birim çemberin üzerindedir ve onun gölgeli $\lvert x_i \rvert \le \lvert y_i \rvert$ kutusu çemberin içindedir. $y$'nin üç ayar değeri $1.4$, $1$ ve $0.8$'dir.
:::

Listemizdeki her matris normu, tekil değerlerin simetrik bir ayar fonksiyonudur. Frobenius normu $\sigma(A)$'nın 2-normu, 2-norm $\sigma(A)$'nın maksimum normu, nükleer norm ise 1-normudur. J. von Neumann bunun her üniter değişmez norm için geçerli olduğunu ispatladı [@vonneumann1937]. $x \in \mathbb{R}^\nu$ için $\operatorname{diag}(x)$, köşegeninde $x_1, \dots, x_\nu$, başka her yerde sıfır bulunan $m \times n$ matris olsun.

::: proposition prop:eym-ui-gauge (Von Neumann) {lean="none: this library has only the direction from norms to gauge functions, for square matrices"}
$\lVert \cdot \rVert$, gerçek $m \times n$ matrisler üzerinde üniter değişmez bir norm olsun. O zaman $\Phi(x) = \lVert \operatorname{diag}(x) \rVert$ simetrik bir ayar fonksiyonudur ve
$$ \lVert A \rVert = \Phi(\sigma(A)) \qquad \text{şu matrislerin her biri için: } A . $$ {#eq:eym-ui-gauge}
Tersine, $\mathbb{R}^\nu$ üzerindeki her $\Phi$ simetrik ayar fonksiyonu için $A \mapsto \Phi(\sigma(A))$ fonksiyonu üniter değişmez bir normdur.
:::

::: proof
$x \mapsto \operatorname{diag}(x)$ dönüşümü doğrusal ve birebirdir, dolayısıyla $\Phi$ bir normdur. $P$, mertebesi $\nu$ olan bir permütasyon matrisi olsun. $\tilde P$, ilk $\nu$ koordinat üzerinde $P$ gibi davranan ve ötekileri sabit bırakan, mertebesi $m$ olan permütasyon matrisi, $\tilde P'$ ise aynısının mertebesi $n$ olanı olsun. O zaman $\operatorname{diag}(Px) = \tilde P \operatorname{diag}(x) \tilde P'^{\mathsf T}$'dir ve iki çarpan da ortogonaldir, dolayısıyla $\Phi(Px) = \Phi(x)$ olur.

Aynı biçimde $D$, elemanları $\pm 1$ olan köşegen bir matris ve $\tilde D = \operatorname{diag}(D, I_{m - \nu})$ olsun. O zaman $\tilde D$ ortogonal olmak üzere $\operatorname{diag}(Dx) = \tilde D \operatorname{diag}(x)$ olur, dolayısıyla $\Phi(Dx) = \Phi(x)$'tir. Son olarak $A = U \operatorname{diag}(\sigma(A)) V^{\mathsf T}$, $U$ ve $V$ ortogonal olmak üzere, bir tam tekil değer ayrışımı olsun. O zaman $\lVert A \rVert = \lVert \operatorname{diag}(\sigma(A)) \rVert = \Phi(\sigma(A))$ olur.

Karşıt için: ortogonal çarpanlar $\sigma(A)$'yı değiştirmediğinden $\Phi(\sigma(A))$'yı da değiştirmez. Bu değer $A \ne 0$ için pozitiftir ve $\sigma(cA) = \lvert c \rvert \sigma(A)$'dır. Zor olan kısım üçgen eşitsizliğidir. Bu, von Neumann'ın @eq:cond-trace-inequality iz eşitsizliğinden çıkar ve @exr:eym-mirsky-gauge ispatı ister.
:::

Karşıt önerme, her simetrik ayar fonksiyonunun bir norm verdiğini gösterir. Ky Fan normları için C3 üçgen eşitsizliğini doğrudan ispatladı [@fan1951]. İki olguya daha ihtiyacımız var. Birincisi, bir ayar fonksiyonunun, elemanlarının mutlak değerleriyle birlikte büyümesidir.

::: proposition prop:eym-gauge-monotone (Monoton ayar fonksiyonu)
$\Phi$, $\mathbb{R}^\nu$ üzerinde simetrik bir ayar fonksiyonu olsun. $i = 1, \dots, \nu$ için $\lvert x_i \rvert \le \lvert y_i \rvert$ ise $\Phi(x) \le \Phi(y)$ olur.
:::

::: proof
İşaretlerin değişmesi $\Phi$'yi değiştirmez, bu yüzden her $i$ için $0 \le x_i \le y_i$ alabiliriz. Her seferinde bir eleman değiştiririz. $x$ ve $y$ yalnızca $i$. elemanda farklı olsun ve $0 \le x_i \le y_i$ olsun; $y_i = 0$ için bunlar eşittir. $t = x_i / y_i \in [0, 1]$ olsun ve $D_i$, $i$. elemanın işaretini değiştirsin. O zaman
$$ x = \frac{1 + t}{2} \, y + \frac{1 - t}{2} \, D_i y , $$
olur, çünkü sağ tarafın $i$. elemanı $\frac{1 + t}{2} y_i - \frac{1 - t}{2} y_i = t y_i$'dir ve öteki elemanlar $y$'ninkilerdir. Üçgen eşitsizliği $\Phi(x) \le \frac{1 + t}{2} \Phi(y) + \frac{1 - t}{2} \Phi(D_i y) = \Phi(y)$ verir. Genel durumda $y$'den $x$'e, her seferinde bir eleman olmak üzere, böyle $\nu$ adımda gidin; $\Phi$ hiçbir adımda artmaz.
:::

::: lean prop:eym-gauge-monotone
:::

@fig:eym-gauge içindeki kutu önermeyi gösterir: $\lvert x_i \rvert \le \lvert y_i \rvert$ olan bütün noktalar, sınırında $y$ bulunan 2-norm yuvarının içindedir. İspat yalnızca norm özelliğini ve işaretlerin değişmesini kullanır. İkinci olgu, Weyl eşitsizliğinin bir biçimidir.

## Dönüm noktası

$\operatorname{rank} B \le k$ olsun, yani $\sigma_{k+1}(B) = 0$. @lem:weyl-singular Weyl eşitsizliği, $X = A - B$, $Y = B$ ve $j = k + 1$ ile $\sigma_{i+k}(A) \le \sigma_i(A - B) + \sigma_{k+1}(B)$ verir. Dolayısıyla
$$ \sigma_i(A - B) \ge \sigma_{i+k}(A) , \qquad i = 1, \dots, \nu . $$ {#eq:eym-weyl-shift}
Rankı $k$ olan bir matris en çok $k$ tekil değeri yok edebilir. Geriye kalanın $i$. tekil değeri en az $\sigma_{i+k}(A)$'dır.

::: theorem thm:eym-mirsky-approximation (Eckart-Young-Mirsky teoremi) {lean="none: this library has only the error of the truncated matrix, not that it is the least error"}
$A$ gerçek bir $m \times n$ matris olsun ve $0 \le k < \nu$ olsun. Ayar fonksiyonu $\Phi$ olan her üniter değişmez norm ve $\operatorname{rank} B \le k$ olan her $m \times n$ matris $B$ için şu geçerlidir:
$$ \lVert A - B \rVert \ge \lVert A - A_k \rVert = \Phi(\sigma_{k+1}, \dots, \sigma_\nu, 0, \dots, 0) . $$ {#eq:eym-mirsky}
:::

::: proof
$A - A_k = \sum_{j > k} \sigma_j u_j v_j^{\mathsf T}$ matrisinin tekil değerleri $\sigma_{k+1}, \dots, \sigma_\nu$ ve $k$ tane sıfırdır. Dolayısıyla @prop:eym-ui-gauge, @eq:eym-mirsky içindeki eşitliği verir. Şimdi $\operatorname{rank} B \le k$ olsun. @eq:eym-weyl-shift gereğince $i = 1, \dots, \nu$ için $\sigma_i(A - B) \ge \sigma_{i+k}(A) \ge 0$ olur; burada $i + k > \nu$ için $\sigma_{i+k}(A) = 0$'dır. Demek ki $\sigma(A - B)$'nin elemanları en az $(\sigma_{k+1}, \dots, \sigma_\nu, 0, \dots, 0)$'ınkiler kadardır. @prop:eym-gauge-monotone ve @prop:eym-ui-gauge gereğince
$$ \lVert A - B \rVert = \Phi(\sigma(A - B)) \ge \Phi(\sigma_{k+1}, \dots, \sigma_\nu, 0, \dots, 0) = \lVert A - A_k \rVert . $$
:::

Bu, **Eckart-Young-Mirsky teoremi**dir. C. Eckart ve G. Young Frobenius durumunu 1936'da [@eckart1936], L. Mirsky genel durumu 1960'ta [@mirsky1960] ispatladı. Sözle söylersek: her üniter değişmez normda rankı $k$ olan en iyi yaklaşım kesik tekil değer ayrışımıdır ve hatası, tekil değerlerin $(\sigma_{k+1}, \dots, \sigma_\nu)$ kuyruğunun normudur. $\sigma$'nın maksimum normu için bu $\sigma_{k+1}$, $\sigma$'nın 2-normu için $(\sigma_{k+1}^2 + \dots + \sigma_\nu^2)^{1/2}$'dir. Bunlar, A1'in başka yollarla ispatladığı @thm:eckart-young teoreminin iki durumudur.

Mirsky'nin pertürbasyon sonucu olan @thm:svdc-mirsky, sınırı tek satırda verir. $E = B - A$ alın; o zaman $A + E = B$'dir ve $\lVert A - B \rVert \ge \lVert \Sigma(A) - \Sigma(B) \rVert$ olur. $\Sigma(A) - \Sigma(B)$'nin köşegeninde $i \le k$ için $\sigma_i(A) - \sigma_i(B)$, $i > k$ için $\sigma_i(A)$ elemanları bulunur. Dolayısıyla @prop:eym-gauge-monotone ve bir permütasyon $\lVert A - B \rVert \ge \Phi(\sigma_{k+1}, \dots, \sigma_\nu, 0, \dots, 0)$ verir. İki ispat da aynı fikre dayanır: tekil değerler, değişimin normundan daha fazla hareket etmez.

## İki sonuç

::: corollary cor:eym-ky-fan (Ky Fan normları) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no Ky Fan norms and no Eckart-Young theorem"}
$1 \le j \le \nu$ ve $0 \le k < \nu$ için
$$ \min_{\operatorname{rank} B \le k} \lVert A - B \rVert_{(j)} = \sigma_{k+1} + \sigma_{k+2} + \dots + \sigma_{k+j} , $$
burada $i > \nu$ için $\sigma_i = 0$'dır.
:::

::: proof
Ky Fan $j$-normu, $\Phi(x)$ en büyük $j$ tane $\lvert x_i \rvert$'nin toplamı olmak üzere $\Phi(\sigma(A))$'dır. Bu $\Phi$ simetrik bir ayar fonksiyonudur ve @thm:eym-mirsky-approximation uygulanır. $(\sigma_{k+1}, \dots, \sigma_\nu, 0, \dots, 0)$'ın en büyük $j$ elemanı $\sigma_{k+1}, \dots, \sigma_{k+j}$'dir.
:::

::: corollary cor:eym-nuclear (Nükleer norm ve Schatten normları) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no nuclear or Schatten norms"}
$0 \le k < \nu$ ve $1 \le p < \infty$ için
$$ \min_{\operatorname{rank} B \le k} \lVert A - B \rVert_* = \sum_{j > k} \sigma_j , \qquad \min_{\operatorname{rank} B \le k} \lVert A - B \rVert_{S_p} = \Bigl( \sum_{j > k} \sigma_j^p \Bigr)^{1/p} . $$ {#eq:eym-nuclear}
:::

::: proof
Schatten $p$-normu $\sigma(A)$'nın $p$-normudur, yani simetrik bir ayar fonksiyonudur; $\lVert A \rVert_*$ nükleer normu ise $p = 1$ durumudur. @thm:eym-mirsky-approximation teoremini uygulayın.
:::

## Frobenius normunda teklik

Minimum noktası tek olmayabilir. $A = \operatorname{diag}(2, 1)$ ve $k = 1$ için, $1 \le b \le 3$ olan her $B = \operatorname{diag}(b, 0)$ matrisinde $\lVert A - B \rVert_2 = 1$'dir ve bu en küçük değerdir (@exr:eym-two-norm-unique). $\sigma_k = \sigma_{k+1}$ ise kesik tekil değer ayrışımının kendisi tek değildir. Frobenius normunda teklik yalnızca bu durumda bozulur.

::: theorem thm:eym-frobenius-unique (Frobenius normunda teklik) {lean="none: Mathlib has no singular value decomposition of a rectangular matrix, so no truncation A_k and no Eckart-Young theorem"}
$1 \le k < \nu$ ve $\sigma_k > \sigma_{k+1}$ olsun. $\operatorname{rank} B \le k$ ve $\lVert A - B \rVert_F = \lVert A - A_k \rVert_F$ ise $B = A_k$'dir.
:::

::: proof
$B$'nin sütun uzayının boyutu en çok $k \le m$'dir. $P$, $\mathbb{R}^m$'nin bu uzayı içeren $k$ boyutlu bir alt uzayı üzerine, rankı $k$ olan ortogonal izdüşüm matrisi olsun; o zaman $PB = B$'dir. $A - B = (I - P) A + (PA - B)$ yazın. $(I - P)(PA - B) = 0$ olduğundan iki terim iz iç çarpımında ortogonaldir ve
$$ \lVert A - B \rVert_F^2 = \lVert (I - P) A \rVert_F^2 + \lVert PA - B \rVert_F^2 \ge \lVert A \rVert_F^2 - \lVert PA \rVert_F^2 . $$ {#eq:eym-pythagoras}
$u_1, \dots, u_m$, bir tam tekil değer ayrışımının sol tekil vektörleri olsun ve $j > \nu$ için $\sigma_j = 0$ olsun. O zaman $w_j = \lVert P u_j \rVert^2 \in [0, 1]$ ve $\sum_j w_j = \operatorname{tr} P = k$ olmak üzere $\lVert PA \rVert_F^2 = \operatorname{tr}(P A A^{\mathsf T}) = \sum_j \sigma_j^2 w_j$ olur. Dolayısıyla $\sum_{j \le k} (w_j - 1) = - \sum_{j > k} w_j$ ve
$$ \sum_j \sigma_j^2 w_j - \sum_{j \le k} \sigma_j^2 \le \sigma_k^2 \sum_{j \le k} (w_j - 1) + \sigma_{k+1}^2 \sum_{j > k} w_j = (\sigma_{k+1}^2 - \sigma_k^2) \sum_{j > k} w_j \le 0 . $$
Bu, @eq:eym-pythagoras ile birlikte $\lVert A - B \rVert_F^2 \ge \sum_{j > k} \sigma_j^2 = \lVert A - A_k \rVert_F^2$ verir. Varsayım gereği eşitlik vardır, dolayısıyla her adımda eşitlik vardır. $\sigma_{k+1}^2 < \sigma_k^2$ olduğundan bu, $j > k$ için $w_j = 0$ olmasını, o zaman da $j \le k$ için $w_j = 1$ olmasını zorunlu kılar. Demek ki $j \le k$ için $P u_j = u_j$ ve $P = U_k U_k^{\mathsf T}$'dir. @eq:eym-pythagoras içindeki eşitlik ayrıca $B = PA = U_k U_k^{\mathsf T} A = A_k$ verir.
:::

İspat, @thm:eym-mirsky-approximation teoreminin Frobenius durumunu, Weyl eşitsizliğini kullanmayan bir yoldan bir kez daha verir. Temel bileşenler için şunu söyler. $\lambda_k > \lambda_{k+1}$ ise ilk $k$ bileşenden yeniden oluşturma, $k$ boyuttan yapılan tek en iyi yeniden oluşturmadır.

## Rakamlar üzerinde bir kontrol

@fig:eym-tail, @thm:eym-mirsky-approximation teoremini merkezlenmiş $A = X_c$ rakamları üzerinde test eder; bu, $\lVert A \rVert_F = 1469.37$ ve $\sigma_1 = 567.01$ olan $1797 \times 64$ boyutlu bir matristir. Program her $k$ için $A - A_k$'yi oluşturur, normlarını matristen hesaplar ve bunları tekil değerlerin kuyruklarıyla karşılaştırır. $\lVert A \rVert_F$'ye göre $10^{-9}$ bağıl hata içinde uyuşurlar.

::: figure fig:eym-tail {fig=c5-eym-tail width=0.9}
Merkezlenmiş $A = X_c$ rakamlarının $A_k$ kesik tekil değer ayrışımının $k = 0, \dots, 40$ için hataları. Noktalar, $A - A_k$ matrisinden hesaplanan $\lVert A - A_k \rVert_F$ (üstte) ve $\lVert A - A_k \rVert_2$ (altta) değerleridir. Eğriler $(\sum_{j > k} \sigma_j^2)^{1/2}$ ve $\sigma_{k+1}$ kuyruklarıdır. $k = 1, 5, 10$ ve 20'de Frobenius hatası 1355.57, 991.19, 751.79 ve 477.71, 2-norm hatası 542.25, 325.82, 226.32 ve 138.58'dir.
:::

@sec:eym-choose kısmının $\%80$ için bulduğu sayı olan $k = 13$'te üç hata şunlardır:
$$ \lVert A - A_{13} \rVert_2 = \sigma_{14} = 195.70 , \qquad \lVert A - A_{13} \rVert_F = 652.35 , \qquad \lVert A - A_{13} \rVert_* = 3696.86 . $$
Bağıl Frobenius hatası $652.35 / 1469.37 = 0.4440$'tır ve $1 - 0.4440^2 = 0.8029$, @sec:eym-choose kısmındaki $\%80.29$'luk paydır. `TestEckartYoungTails` testi üç normu $k = 1, 2, 5, 10, 13, 20$ ve 29 için, kuyruğun normuna göre $10^{-10}$ bağıl hatayla kuyruklarla karşılaştırır. 2-normdaki hata, Frobenius normundakinden daha yavaş düşer. 13'lük bir rank en büyük doğrultuları yok eder, ama geriye kalan her doğrultu hâlâ $\sigma_{14}$'e kadar değer taşır.

::: check chk:eym-milestone
1. $A = \operatorname{diag}(4, 2, 1)$ olsun. Rankı 1 olan bir yaklaşımın 2-normda, Frobenius normunda ve nükleer normda en küçük hatasını bulun.
2. $\Phi(x) = \max(\lvert x_1 \rvert, \lvert x_2 \rvert) + \lvert x_1 + x_2 \rvert$, $\mathbb{R}^2$ üzerinde simetrik bir ayar fonksiyonu mudur?
3. @thm:eym-frobenius-unique, $A = I_2$ ve $k = 1$ için neden geçerli değildir?
:::
