---
title: Toplam en küçük kareler
source: content/C3-numerical-linear-algebra/05-singular-value-decomposition/07-svdc-tls.md
source_hash: "b62b6f8b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

En küçük kareler yöntemi bütün hatayı $b$ içine koyar: $A x = b$ sisteminin çözülebilir olması için $b$'yi olabildiğince az değiştirir. Birçok uydurma probleminde matris de ölçülmüştür. Her iki koordinatında hata olan noktalara bir doğru uydururken en küçük kareler yöntemi düşey uzaklıkları ölçer, oysa doğal ölçü dik uzaklıktır. Pearson doğruları 1901'de bu biçimde uydurdu [@pearson1901]. Golub ve Van Loan analizi tekil değer ayrışımı ile verdi [@golubvanloan1980].

::: definition def:svdc-tls (Toplam en küçük kareler)
$A$, $m > n$ olan gerçek bir $m \times n$ matris ve $b \in \mathbb R^{m}$ olsun. Şu probleme **toplam en küçük kareler problemi** (total least squares problem) denir:
$$ \min \bigl\lVert [\Delta A, \; \Delta b] \bigr\rVert_F \quad \text{şu koşulla: } \quad (A + \Delta A) x = b + \Delta b . $$ {#eq:svdc-tls}
Kısıtı en küçük düzeltmeyle sağlayan bir $x$ vektörü, bir toplam en küçük kareler çözümüdür ve $x_{\mathrm{TLS}}$ ile gösterilir.
:::

::: lean def:svdc-tls
:::

$C = [A, \; b]$ ($m \times (n + 1)$ boyutlu) ve $\Delta C = [\Delta A, \; \Delta b]$ yazın. Kısıt, $z = (x, -1)$ için $(C + \Delta C) z = 0$ demektir. Yani $C$'ye en yakın olan ve son elemanı 0 olmayan bir sıfır uzayı vektörü bulunan matrisi ararız. @thm:eckart-young gereğince rankı $n$ olan en yakın matris, $C$'nin son tekil üçlüsünden gelir.

::: theorem thm:svdc-tls (Toplam en küçük karelerin çözümü) {lean="none: the proof needs the Eckart-Young theorem for the matrix [A, b] and the interlacing of the singular values of A and of [A, b], and Mathlib has neither"}
$C = [A, \; b]$ matrisinin tekil değerleri $\sigma_1(C) \ge \dots \ge \sigma_{n + 1}(C)$ olsun. $v$, $C$'nin $\sigma_{n + 1}(C)$ için bir birim sağ tekil vektörü olsun ve bileşenleri $v_1, \dots, v_{n + 1}$ olsun. Eğer
$$ \sigma_n(A) > \sigma_{n + 1}(C) , $$ {#eq:svdc-tls-cond}
ise $v_{n + 1} \ne 0$ olur ve @eq:svdc-tls probleminin tek çözümü şudur:
$$ x_{\mathrm{TLS}} = -\frac{1}{v_{n + 1}} \, (v_1, \dots, v_n)^{\mathsf T} , \qquad \Delta C = -C v v^{\mathsf T} , \qquad \lVert \Delta C \rVert_F = \sigma_{n + 1}(C) . $$ {#eq:svdc-tls-x}
Bu çözüm aynı zamanda $(A^{\mathsf T} A - \sigma_{n + 1}(C)^{2} I) x = A^{\mathsf T} b$ denklemini de sağlar.
:::

::: proof
$\sigma = \sigma_{n + 1}(C)$ yazın. $\Delta C$ ve $x$ kısıtı sağlasın ve $z = (x, -1)$ olsun. O zaman $\Delta C z = -C z$ olur, dolayısıyla
$$ \lVert \Delta C \rVert_F \ge \lVert \Delta C \rVert_2 \ge \frac{\lVert \Delta C z \rVert}{\lVert z \rVert} = \frac{\lVert C z \rVert}{\lVert z \rVert} \ge \sigma , $$
çünkü $\sigma^{2}$, $C^{\mathsf T} C$ matrisinin en küçük özdeğeridir. Sonra $v_{n + 1} \ne 0$ olduğunu gösterelim: $\lVert w \rVert = 1$ olmak üzere $v = (w, 0)$ olsaydı $\sigma = \lVert C v \rVert = \lVert A w \rVert \ge \sigma_n(A)$ olurdu ve bu @eq:svdc-tls-cond koşuluna aykırıdır. Demek ki @eq:svdc-tls-x içindeki $x$ tanımlıdır ve $z = (x, -1) = -v / v_{n + 1}$ olur. $\Delta C = -C v v^{\mathsf T}$ ile $(C + \Delta C) v = C v - C v = 0$ olur, yani kısıt sağlanır ve $\lVert \Delta C \rVert_F = \lVert C v \rVert \lVert v \rVert = \sigma$ elde edilir. Sınıra ulaşılır.

Teklik için: $\lVert \Delta C' \rVert_F = \sigma$ olan bir $x'$ çözümünde zincirdeki eşitsizlikler eşitliğe dönüşür. Bu yüzden $z' = (x', -1)$, $\lVert C z \rVert / \lVert z \rVert$ ifadesinin en küçük değerine ulaşır. O zaman $z'$, $C^{\mathsf T} C$ matrisinin $\sigma^{2}$ özdeğerine ait bir özvektörüdür. Bu özdeğer basittir. Gerçekten $A^{\mathsf T} A$, $C^{\mathsf T} C$ matrisinin bir esas alt matrisidir ve Cauchy iç içe geçme teoremi (@cor:man-interlacing) $\sigma_n(C) \ge \sigma_n(A) > \sigma$ sonucunu verir. Dolayısıyla $z'$, $v$'nin bir katıdır ve $x' = x$ olur. Son iddiayı @exr:svdc-tls ispatlar.
:::

@eq:svdc-tls-cond sağlanmazsa problemin çözümü olmayabilir ya da birçok çözümü olabilir. `TLS` fonksiyonu bu durumda hata döndürür.

::: algorithm alg:svdc-tls (Toplam en küçük kareler)
1. $C \leftarrow [A, \; b]$ olsun
2. $\sigma_n(A)$, $\sigma_{n + 1}(C)$ ve $C$'nin $\sigma_{n + 1}(C)$ için sağ tekil vektörü $v$'yi hesaplayın
3. $\sigma_n(A) \le \sigma_{n + 1}(C)$ ise: durun, çözüm ya yoktur ya da tek değildir
4. $x = -(v_1, \dots, v_n)^{\mathsf T} / v_{n + 1}$ ve $\sigma_{n + 1}(C)$ değerlerini döndürün
:::

Maliyet, $A$ ve $C$ için iki tekil değer ayrışımının maliyetidir. Bu, QR ile en küçük kareler yönteminin en az dört katıdır. $m$, $n$'den çok büyükse önce $C$'nin bir QR ayrışımı her iki problemi de $n + 1$ mertebesinde matrislere indirger, çünkü $R$ çarpanının baştaki bloğu $A$'nınkidir. $(A^{\mathsf T} A - \sigma^{2} I) x = A^{\mathsf T} b$ denklemi yöntemleri karşılaştırır. En küçük kareler bunu $\sigma = 0$ ile çözer, Tikhonov $\lambda^{2} I$ ekler. Toplam en küçük kareler $\sigma^{2} I$ çıkarır ve bu, matrisi tekile daha yakın yapar. Dolayısıyla $\lVert x_{\mathrm{TLS}} \rVert \ge \lVert x_{\mathrm{LS}} \rVert$ olur ve problem en küçük kareler probleminden daha kötü koşulludur.

Orijinden geçen bir $y = \eta t$ doğrusu için $A = t$ ve $b = y$ birer sütundur ve $z = (\eta, -1)$ olur. $\lVert C z \rVert^{2} / \lVert z \rVert^{2} = \sum (\eta t_i - y_i)^{2} / (1 + \eta^{2})$ oranı, noktaların doğruya olan dik uzaklıklarının kareleri toplamıdır. Yani toplam en küçük kareler dik uzaklıklı uydurmadır ve en küçük değer $\sigma_2(C)^{2}$'dir. @fig:svdc-tls içindeki resimde bu toplam $5.42$'dir, en küçük kareler doğrusunda ise $5.81$'dir. En küçük kareler eğimi yassılaştırır, çünkü $t$ içindeki hatalar verilerde fazladan yayılma gibi davranır. Toplam en küçük kareler, bütün sütunlardaki hataların bağımsız ve aynı büyüklükte olduğunu varsayar. Aksi hâlde sütunlar önce ölçeklenmelidir.

::: figure fig:svdc-tls {fig=c3-svdc-tls width=0.95}
Her iki koordinatında hata olan, merkezlenmiş 12 noktaya uydurulan $y = \eta t$ doğrusu. Solda: eğimi 0.67 olan en küçük kareler doğrusu, düşey uzaklıkların karelerini en küçük yapar (gri doğru parçaları). Sağda: eğimi 0.82 olan toplam en küçük kareler doğrusu, dik uzaklıkların karelerini en küçük yapar.
:::

::: check chk:svdc-tls
1. $b$, $A$'nın sütun uzayında olduğunda $x_{\mathrm{TLS}}$ nedir?
2. @fig:svdc-tls içindeki toplam en küçük kareler eğimi neden en küçük kareler eğiminden daha diktir?
3. $A$'nın bir sıfır sütunu olduğunda @alg:svdc-tls ne yapar?
:::
