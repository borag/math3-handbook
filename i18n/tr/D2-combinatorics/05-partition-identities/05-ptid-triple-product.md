---
title: Jacobi üçlü çarpımı
source: content/D2-combinatorics/05-partition-identities/05-ptid-triple-product.md
source_hash: "bc807ed4"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Beşgen sayı teoreminin, ikinci bir değişkeni olan bir atası vardır. C. G. J. Jacobi onu 1829'da eliptik fonksiyonlar üzerindeki çalışmasında buldu. Orada $\sum_k x^k q^{k^2}$ toplamları teta fonksiyonlarıdır. Biz onu E. M. Wright'ın [@wright1965] bir eşlemesiyle ispatlıyoruz. Bu eşleme bir Ferrers diyagramını kareyle değil, dikdörtgenle keser. Sonra ondan beşgen sayı teoremini ve Gauss'un iki özdeşliğini türetiriz.

## İfade

Bu kısımdaki çarpımların çarpanları $1 + x q^j$ ve $1 + x^{-1} q^j$ biçimindedir. Katsayıları $x$ değişkenli Laurent polinomları, yani $k \in \mathbb{Z}$ olmak üzere $\sum_k c_k x^k$ biçiminde sonlu toplamlar olan $q$ değişkenli formal kuvvet serileriyle çalışırız. Böyle seriler her zamanki gibi toplanabilir ve çarpılabilir, çünkü bir çarpımın her katsayısı sonlu bir toplamdır.

::: theorem thm:ptid-triple-product (Jacobi üçlü çarpımı) {lean="none: rests on Wright's bijection"}
Katsayıları $x$ değişkenli Laurent polinomları olan $q$ değişkenli formal kuvvet serileri olarak,
$$ \prod_{n \ge 1} (1 - q^n)(1 + x q^n)(1 + x^{-1} q^{n-1}) = \sum_{k = -\infty}^{\infty} x^k q^{k(k+1)/2} , $$ {#eq:ptid-triple-wright}
ve buna denk olarak
$$ \prod_{n \ge 1} (1 - q^{2n})(1 + x q^{2n-1})(1 + x^{-1} q^{2n-1}) = \sum_{k = -\infty}^{\infty} x^k q^{k^2} . $$ {#eq:ptid-triple-product}
:::

@eq:ptid-triple-product özdeşliğine **Jacobi üçlü çarpımı** (Jacobi triple product) denir. Sağ tarafta, $q^m$ sabitlendiğinde $x^k q^{k^2}$ terimi için $|k| \le \sqrt{m}$ olur, bu yüzden $q^m$'nin her katsayısı $x$ değişkenli bir Laurent polinomudur. Solda da aynısı geçerlidir: $q^m$'nin katsayısı yalnızca $2n - 1 \le m$ olan çarpanları içerir. İlk biçim @eq:ptid-triple-wright, Wright'ın eşlemesinin ispatladığı biçimdir. İkincisini ispatın sonunda ondan türetiriz.

## Wright'ın eşlemesi

@eq:ptid-triple-wright eşitliğini $(q; q)_\infty$'a bölün. İddia şu hâle gelir:
$$ \prod_{n \ge 1} (1 + x q^n)(1 + x^{-1} q^{n-1}) = \frac{1}{(q; q)_\infty} \sum_{k = -\infty}^{\infty} x^k q^{k(k+1)/2} . $$ {#eq:ptid-triple-divided}
Sol tarafı @eq:ptid-signed-distinct içindeki gibi açın. Bir terim, $1 + x q^n$ çarpanlarından pozitif tam sayıların sonlu bir $A$ kümesini, $1 + x^{-1} q^{n-1}$ çarpanlarından da negatif olmayan tam sayıların sonlu bir $B$ kümesini seçer. Bu terim $x^{|A| - |B|} q^{\Sigma A + \Sigma B}$ olur. Burada $\Sigma A$, $A$'nın elemanlarının toplamıdır. Böylece solda $x^k$'nin katsayısı, $|A| - |B| = k$ olan $(A, B)$ ikilileri üzerinden $q^{\Sigma A + \Sigma B}$ toplamıdır. Sağda ise bu katsayı, $q^{k(k+1)/2}$ ile bütün bölüntülerin üreteç fonksiyonunun çarpımıdır. Bir eşleme, her $k$ için eşitliği ispatlar.

$|A| = a$ ve $|B| = b$ olsun, yani $k = a - b$. Elemanları azalan sırayla yazın: $A_1 > \dots > A_a \ge 1$ ve $B_1 > \dots > B_b \ge 0$. Her kümeden bir merdiven çıkarın:
$$ \alpha_i = A_i - (a - i + 1) , \qquad \beta_i = B_i - (b - i) . $$ {#eq:ptid-wright-staircases}
$A_i$ her adımda en az 1 azaldığı için $\alpha_1 \ge \dots \ge \alpha_a \ge 0$ olur. Yani $\alpha$ en çok $a$ parçalı bir bölüntüdür ve $\beta$ en çok $b$ parçalı bir bölüntüdür. Şimdi @fig:ptid-triple-product içindeki gibi $\lambda$'yı üç bölgeden kurun:

- sol üst köşede $b$ satır ve $a$ sütunlu bir dikdörtgen;
- dikdörtgenin sağında $\beta$'nın parçaları, öyle ki $i \le b$ için $i$. satırda $a + \beta_i$ hücre olsun;
- dikdörtgenin altında $\alpha'$ eşleniği. $\alpha$ en çok $a$ parçalı olduğundan parçaları en çok $a$'dır.

::: figure fig:ptid-triple-product {fig=d2-ptid-triple-product width=0.95}
Wright'ın dönüşümünün $A = \{7, 5, 4, 1\}$, $B = \{3, 0\}$ ikilisi üzerindeki etkisi; burada $k = 4 - 2 = 2$. $4, 3, 2, 1$ ve $1, 0$ merdivenleri geriye $\alpha = 3 + 2 + 2$ ve $\beta = 2$ bırakır. $\lambda = 6 + 4 + 3 + 3 + 1$ bölüntüsü, renkli çizilen 2 satır ve 4 sütunlu bir dikdörtgendir; sağında $\beta$, altında $\alpha$'nın eşleniği olan $3 + 3 + 1$ vardır. Büyüklüğü $20 - 3 = 17$'dir.
:::

Merdivenler $a(a + 1)/2$ ve $b(b - 1)/2$ hücre içerir. Böylece $\Sigma A + \Sigma B = |\alpha| + |\beta| + a(a + 1)/2 + b(b - 1)/2$ olur, buna karşılık $|\lambda| = ab + |\alpha| + |\beta|$'dır. Fark şudur:
$$ \frac{a(a + 1)}{2} + \frac{b(b - 1)}{2} - ab = \frac{(a - b)^2 + (a - b)}{2} = \frac{k(k + 1)}{2} . $$ {#eq:ptid-wright-weight}

::: lemma lem:ptid-wright (Wright'ın eşlemesi) {lean="none: a long bijection"}
Her $k$ tam sayısı için $(A, B) \mapsto \lambda$ dönüşümü, $|A| - |B| = k$ olan ikililerden bütün bölüntülere bir eşlemedir ve $\Sigma A + \Sigma B = |\lambda| + k(k + 1)/2$ olur.
:::

::: proof
Ağırlık @eq:ptid-wright-weight ile verilir. Tersini bulalım. $\lambda$ bir bölüntü olsun ve parça sayısını aşan $r$ değerleri için $\lambda_r = 0$ alın. $f(r) = \lambda_r - r$ sayıları $r$ ile kesin olarak azalır ve $f(r) \to -\infty$ olur. $b$, $f(r + 1) < k$ olan en küçük $r \ge 0$ olsun. $(A, B)$ ikilisi varsa bu, onun $b$ değeridir: dikdörtgenin $b$. satırında $\lambda_b \ge a = b + k$ hücre vardır ve $b + 1$. satırda $\lambda_{b+1} = \alpha'_1 \le a$ hücre vardır, dolayısıyla $f(b) \ge k > f(b + 1)$ olur.

Tersine, $a = b + k$ alın. $k < 0$ ise $r < -k$ için $f(r + 1) \ge -r - 1 \ge k$ olur, yani $b \ge -k$ ve $a \ge 0$ olur. $b$'nin seçiminden, $b \ge 1$ olduğunda $\lambda_b \ge b + k = a$ ve $\lambda_{b+1} \le a$ olur. Yani ilk $b$ satır dikdörtgeni içerir ve alttaki satırlarda en çok $a$ hücre vardır. $i \le b$ için $\beta_i = \lambda_i - a$ alın ve $\alpha$, en çok $a$ parçalı olan $(\lambda_{b+1}, \lambda_{b+2}, \dots)$ bölüntüsünün eşleniği olsun. O zaman @eq:ptid-wright-staircases yeniden $A$ ve $B$'yi verir ve iki dönüşüm birbirini geri alır.
:::

::: proof (Üçlü çarpımın ispatı)
@lem:ptid-wright ve @eq:ptid-euler-product gereğince $|A| - |B| = k$ olan ikililerin üreteç fonksiyonu $q^{k(k+1)/2} / (q; q)_\infty$'dur. $x^k$ ile çarpın ve $k$ üzerinden toplayın. Bu, @eq:ptid-triple-divided eşitliğini ispatlar. $(q; q)_\infty$ ile çarpınca @eq:ptid-triple-wright elde edilir.

@eq:ptid-triple-product için @eq:ptid-triple-wright içinde $q$ yerine $q^2$, $x$ yerine $x q^{-1}$ koyun. Çarpanlar $1 - q^{2n}$, $1 + x q^{2n-1}$ ve $1 + x^{-1} q^{2n-1}$ olur, $x^k q^{k(k+1)}$ de $x^k q^{k^2}$ olur. Bu yerine koyma, $x^k q^m$ terimini $x^k q^{2m - k}$ terimine gönderir. Sol tarafın bir teriminde $k \le |A| \le \Sigma A \le m$ olduğundan $2m - k \ge m$ olur. Dolayısıyla sonucun her katsayısı sonlu bir toplamdır ve yerine koyma toplamlara ve çarpımlara uyar.
:::

İspat teoremden daha fazlasını verir. Sabit bir $k \ge 0$ için dikdörtgenin büyüklüğü bölüntüleri sınıflar ve bölgelerin serileri @prop:ptid-at-most-k-parts içindeki serilerdir. Böylece şu eşitlik elde edilir:
$$ \sum_{b \ge 0} \frac{q^{b(b + k)}}{(q)_b \, (q)_{b+k}} = \frac{1}{(q; q)_\infty} , $$ {#eq:ptid-durfee-rectangle}
Bu, $k = 0$ için @eq:ptid-durfee eşitliğidir. @exr:ptid-durfee-rectangle, bunu $b \times (b + k)$ hücrelik en büyük dikdörtgenle doğrudan ispatlar.

## Özel durumlar

İki tarafın da anlamlı olduğu her $x$ değeri bir özdeşlik verir. Önce beşgen sayı teoremi geri gelir.

::: proof (Beşgen sayı teoreminin ikinci ispatı)
@eq:ptid-triple-wright içinde $q$ yerine $q^3$, $x$ yerine $-q^{-1}$ koyun. Çarpanlar $1 - q^{3n}$, $1 - q^{3n-1}$ ve $1 - q^{3n-2}$ olur ve birlikte $(q; q)_\infty$'u verir. $x^k q^{3k(k+1)/2}$ terimi $(-1)^k q^{k(3k+1)/2}$ olur. $k$ yerine $-k$ koyarak @eq:ptid-pentagonal elde edin. Daha önceki gibi, $x^k q^m$ terimi $\pm q^{3m - k}$ terimine gider ve $3m - k \ge 2m$ olur, bu yüzden yerine koymaya izin vardır.
:::

$x = \pm 1$ iki özdeşlik daha verir. Bunları C. F. Gauss biliyordu.

::: corollary cor:ptid-gauss-identities (Gauss özdeşlikleri) {lean="none: rests on the triple product"}
$q$ değişkenli formal kuvvet serileri olarak,
$$ \sum_{k = -\infty}^{\infty} (-1)^k q^{k^2} = \frac{(q; q)_\infty}{(-q; q)_\infty} \qquad \text{ve} \qquad \sum_{k \ge 0} q^{k(k+1)/2} = \frac{(q^2; q^2)_\infty}{(q; q^2)_\infty} . $$ {#eq:ptid-gauss}
:::

::: proof
@eq:ptid-triple-product ve @eq:ptid-triple-wright içinde $q^m$'nin her katsayısı $x$ değişkenli bir Laurent polinomudur, dolayısıyla $x = \pm 1$ koyabiliriz. @eq:ptid-triple-product içinde $x = -1$ için sol taraf $\prod (1 - q^{2n})(1 - q^{2n-1})^2 = (q; q)_\infty \, (q; q^2)_\infty$ olur ve @eq:ptid-odd-distinct gereğince $(q; q^2)_\infty = 1/(-q; q)_\infty$ olur. @eq:ptid-triple-wright içinde $x = 1$ için sol taraf $2 (q; q)_\infty (-q; q)_\infty^2$ olur, çünkü $1 + x^{-1} q^0$ çarpanı 2'dir. Sağda $k$ ve $-1 - k$ aynı üsü verir, bu yüzden toplam, $k \ge 0$ üzerindeki toplamın iki katıdır. 2'ye bölün ve $(q; q)_\infty (-q; q)_\infty = (q^2; q^2)_\infty$ eşitliğini ve bir kez daha @eq:ptid-odd-distinct eşitliğini kullanın.
:::

İlk özdeşlik $1 - 2q + 2q^4 - 2q^9 + 2q^{16} - \dots$ biçiminde açılır, ikincisi ise $q^n$'leri $n = 0, 1, 3, 6, 10, \dots$ üçgensel sayıları üzerinden toplar. Her özdeşlik, bir çarpımın bölüntüleri işaretle saydığını ve işaretli sayımın kareler ya da üçgensel sayılar dışında sıfır olduğunu söyler. @exr:ptid-gauss bunları bu biçimde okur. @eq:ptid-triple-wright içinde $x = -1$ değeri $0 = 0$ verir, çünkü $1 + x^{-1}$ çarpanı sıfırdır ve $k$ ile $-1 - k$ terimleri birbirini götürür.

::: check chk:ptid-triple-product
1. Wright dönüşümünü $A = \{3, 1\}$ ve $B = \{0\}$ ikilisine uygulayın ve ağırlığı kontrol edin.
2. Wright dönüşümünün $\lambda = 3 + 1$ bölüntüsüne gönderdiği, $k = -1$ olan $(A, B)$ ikilisini bulun.
3. $(q; q)_\infty / (-q; q)_\infty$ ifadesini $q^4$'e kadar açın ve @eq:ptid-gauss ile karşılaştırın.
:::
