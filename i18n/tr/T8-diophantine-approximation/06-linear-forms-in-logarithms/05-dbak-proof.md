---
title: İspatın sonu
source: content/T8-diophantine-approximation/06-linear-forms-in-logarithms/05-dbak-proof.md
source_hash: "43a68f91"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$J_1$ adımdan sonra $\varphi_m$ fonksiyonlarının sıfırları katsayılardan daha çoktur. Bundan bütün katsayıların sıfır olduğu çıkar mı? Üstel fonksiyonların toplamları için cevabı bir determinant verir.

::: lemma lem:dbak-exponential (Çok sayıda sıfırı olan üstel polinomlar) {lean="none: not in the pinned Mathlib in this form"}
$a_1, \dots, a_s$ farklı ve sıfırdan farklı karmaşık sayılar, $D_1, \dots, D_s \geq 1$ tam sayılar ve $P_i$ derecesi en çok $D_i - 1$ olan bir karmaşık polinom olsun. Şunu varsayalım:
$$ u(l) = \sum_{i=1}^sP_i(l)a_i^l = 0 \qquad\text{şu değerler için: } l = 1, 2, \dots, D_1 + \dots + D_s . $$ {#eq:dbak-exponential}
O zaman bütün $P_i$'ler sıfırdır.
:::

@eq:dbak-exponential eşitliğini $P_i$'lerin katsayıları için bir doğrusal denklem sistemi olarak okuyun. Sistemde bilinmeyen sayısı kadar denklem vardır ve lemma, determinantının sıfır olmadığını söyler. $D_1 = \dots = D_s = 1$ için bu determinantın satırları $(a_1^l, \dots, a_s^l)$ olur ve determinant şudur:
$$ \det(a_i^l) = a_1\cdots a_s\prod_{i<j}(a_j - a_i) . $$ {#eq:dbak-vandermonde}

::: proof
$P_i$'lerin hepsinin birden sıfır olmadığını varsayalım. Sıfır olanları atalım ve ötekiler için $D_i = \deg P_i + 1$ olsun. $E = D_1 + \dots + D_s$ toplamı küçülür ya da aynı kalır, bu yüzden @eq:dbak-exponential $1 \leq l \leq E$ için hâlâ geçerlidir. $E$ üzerinde tümevarımla bir çelişki elde ederiz. $E = 1$ ise, bir $P_1 \neq 0$ sabitiyle $u(1) = P_1a_1$ olur ve bu $0$ değildir.

$E \geq 2$ ve $v(l) = u(l + 1) - a_1u(l)$ olsun. O zaman $1 \leq l \leq E - 1$ için $v(l) = 0$ olur ve $Q_i(x) = a_iP_i(x + 1) - a_1P_i(x)$ olmak üzere $v(l) = \sum_iQ_i(l)a_i^l$ olur. $i \geq 2$ için $Q_i$'nin baş katsayısı, $P_i$'ninkinin $a_i - a_1 \neq 0$ katıdır, bu yüzden $Q_i \neq 0$ polinomunun derecesi $P_i$'ninkiyle aynıdır. $Q_1 = a_1(P_1(x + 1) - P_1(x))$ polinomu, $P_1$ sabitse sıfırdır, aksi hâlde derecesi $\deg P_1 - 1$ olur. $E \geq 2$ olduğundan $Q_i$'lerin hepsi birden sıfır değildir. $\deg Q_i + 1$ sayılarının sıfırdan farklı $Q_i$'ler üzerindeki toplamı $E - 1$'dir. Bu, $E - 1$ için tümevarım hipoteziyle çelişir.
:::

## 1 sayısı olmadan teorem

::: proof (@thm:dbak-homogeneous için ispat)
*Kesim 1: yalnızca logaritmalar.* @eq:dbak-relation bağıntısının geçerli olduğunu varsayalım. $J_1 = 16n^2 + 8n$ olsun ve $N$ büyük olsun. @prop:dbak-extrapolation gereğince $1 \leq l \leq S_{J_1} = N^{2n+2}$ ve $\lvert m\rvert \leq T_{J_1} = N^2/2^{J_1}$ için $\varphi_m(l) = 0$ olur. Büyük $N$ için ayrıca şunlar geçerlidir:
$$ L + 1 \leq N^2, \qquad (L + 1)^{n+1} \leq S_{J_1}, \qquad L \leq T_{J_1} . $$ {#eq:dbak-end-sizes}
Son eşitsizlik için $N^{1/(4n)} \geq 2^{J_1}$ gerekir.

*Sınıflar.* $\alpha_1^{\lambda_1}\cdots\alpha_n^{\lambda_n} = \alpha_1^{\lambda'_1}\cdots\alpha_n^{\lambda'_n}$ ise iki $\lambda, \lambda'$ vektörünü aynı sınıfa koyalım. Bir $C$ sınıfı için $a_C$ bu sayı olsun. $\lambda \in C$ için $e^{\ell(\lambda)l} = a_C^l$ olur, dolayısıyla
$$ \varphi_m(l) = \sum_C\Bigl(\sum_{\lambda \in C}p(\lambda)\gamma(\lambda)^m\Bigr)a_C^l . $$
$a_C$ sayıları birbirinden farklıdır ve $0$ değildir. En çok $(L + 1)^n$ sınıf vardır. @lem:dbak-exponential sabit polinomlarla şunu verir:
$$ \sum_{\lambda \in C}p(\lambda)\gamma(\lambda)^m = 0 \qquad\text{şunlar için: her sınıf } C \text{ ve bütün } \lvert m\rvert \leq T_{J_1} . $$ {#eq:dbak-class}

*Bir sınıf.* $\lambda \neq \lambda'$ nasıl aynı sınıfta olabilir? O zaman $\ell(\lambda - \lambda')$, $2\pi i$'nin bir katıdır. $\ell \colon \mathbb{Z}^n \to \mathbb{C}$ dönüşümü birebirdir, çünkü logaritmalar bağımsızdır. Bu yüzden $\ell(\mu) \in 2\pi i\mathbb{Z}$ koşulunu sağlayan $\mu \in \mathbb{Z}^n$ vektörleri, $\mathbb{Z}$'nin bir alt grubuna izomorf olan bir grup oluşturur. Bu grup $0$ ise $C$'nin tek bir elemanı vardır ve $m = 0$ için @eq:dbak-class, $p(\lambda) = 0$ verir.

Aksi hâlde grubu bir $\tau \neq 0$ elemanı üretsin. O zaman $C$, $t$ tam sayı olmak üzere $\lambda^0 + t\tau$ vektörlerinden oluşur. $\tau$'nun en az bir koordinatı $0$ değildir ve vektörlerin koordinatları $0$ ile $L$ arasındadır, bu yüzden $t$'nin en çok $L + 1$ değeri vardır. @lem:dbak-exponents gereğince $\gamma_r(\tau) \neq 0$ olan bir $r$ indisi vardır. Şu sayılar
$$ x_t = \gamma_r(\lambda^0 + t\tau) = \gamma_r(\lambda^0) + t\,\gamma_r(\tau) $$
birbirinden farklıdır. @eq:dbak-class içinde $k = 0, 1, \dots, L$ ile $m = ke_r$ alalım. Bu mertebelere izin vardır, çünkü $L \leq T_{J_1}$. $0 \leq k \leq L$ için $\sum_tp(\lambda^0 + t\tau)x_t^k = 0$ elde ederiz. Bu, derecesi en çok $L$ olan her $G$ polinomu için $\sum_tp(\lambda^0 + t\tau)G(x_t) = 0$ olduğunu söyler. Bir $t_0$ için $G$'yi, $x_{t_0}$'da $1$ değerini ve sayısı en çok $L$ olan öteki $x_t$'lerde $0$ değerini alacak şekilde seçelim. Böylece $p(\lambda^0 + t_0\tau) = 0$ olur.

Demek ki bütün $p(\lambda)$'lar $0$'dır. Bu, @prop:dbak-auxiliary ile çelişir. O hâlde $\log\alpha_1, \dots, \log\alpha_n$, $\overline{\mathbb{Q}}$ üzerinde doğrusal bağımsızdır.

*Kesim 2: 1 sayısıyla birlikte.* $1, \log\alpha_1, \dots, \log\alpha_n$ sayılarının $\overline{\mathbb{Q}}$ üzerinde doğrusal bağımlı olduğunu varsayalım. Kesim 1 gereğince böyle bir bağıntıda $1$'in katsayısı $0$ değildir. Ötekilerin hepsi birden $0$ değildir. $\alpha_i$'leri yeniden numaralandırıp bölelim:
$$ \beta_0 + \beta_1\log\alpha_1 + \dots + \beta_{n-1}\log\alpha_{n-1} = \log\alpha_n, \qquad \beta_0 \neq 0 . $$ {#eq:dbak-relation-one}
Şimdi $n = 1$ durumuna izin vardır. $K$ cismi ve $D$ tam sayısı $\beta_0$'ı da hesaba katar. İspatın üzerinden yeniden geçelim ve nelerin değiştiğini söyleyelim. $L$ parametresi aynıdır, ama bir indis ve bir değişken daha vardır: $0 \leq \lambda_i \leq L$ olmak üzere $\lambda = (\lambda_0, \lambda_1, \dots, \lambda_n)$ ve $m = (m_0, m_1, \dots, m_{n-1})$. $\ell(\lambda)$ ve $\gamma_r(\lambda)$ sayıları, $\lambda_0$ olmadan, @eq:dbak-gamma içindeki gibidir ve
$$ \Phi(z_0, \dots, z_{n-1}) = \sum_\lambda p(\lambda)z_0^{\lambda_0}\exp\Bigl(\lambda_n\beta_0z_0 + \sum_{r=1}^{n-1}\gamma_r(\lambda)z_r\log\alpha_r\Bigr) . $$ {#eq:dbak-phi-one}
@eq:dbak-relation-one gereğince $\ell(\lambda) = \lambda_n\beta_0 + \sum_r\gamma_r(\lambda)\log\alpha_r$ olur. Bu yüzden köşegen üzerinde terim $p(\lambda)z^{\lambda_0}e^{\ell(\lambda)z}$'dir.

*Fonksiyonlar.* $z^{\lambda_0}e^{\lambda_n\beta_0z}$ fonksiyonunun $k$'ninci türevi $q_k(\lambda, z)e^{\lambda_n\beta_0z}$'dir. Buradaki polinom şudur:
$$ q_k(\lambda, z) = \sum_{j=0}^{\min(k, \lambda_0)}\binom kj\frac{\lambda_0!}{(\lambda_0 - j)!}z^{\lambda_0 - j}(\lambda_n\beta_0)^{k-j} . $$
$\Phi$'nin $m$ mertebeli türevi köşegen üzerinde $(\log\alpha_1)^{m_1}\cdots(\log\alpha_{n-1})^{m_{n-1}}\varphi_m(z)$'dir. Burada
$$ \varphi_m(z) = \sum_\lambda p(\lambda)q_{m_0}(\lambda, z)\gamma_1(\lambda)^{m_1}\cdots\gamma_{n-1}(\lambda)^{m_{n-1}}e^{\ell(\lambda)z} , $$ {#eq:dbak-phi-m-one}
ve zincir kuralı $\varphi_m' = \varphi_{m+e_0} + \sum_{r=1}^{n-1}\log\alpha_r \cdot \varphi_{m+e_r}$ verir.

*Kestirimler.* $\lvert q_k(\lambda, z)\rvert \leq (cL)^k\max(1, \lvert z\rvert)^L$ ve $\max(1, \lvert z\rvert)^L \leq e^{L\lvert z\rvert}$ olur. Bir $l \geq 0$ tam sayısı için $D^kq_k(\lambda, l)$ sayısı $K$'nin bir cebirsel tam sayısıdır ve eşlenikleri aynı sınıra sahiptir. Bu yüzden @lem:dbak-values değişmeden geçerlidir. @prop:dbak-auxiliary içinde artık en çok $(N^2 + 1)^nN \leq 2^nN^{2n+1}$ denklem vardır. Bilinmeyenlerin sayısı $(L + 1)^{n+1} > N^{2n + 2 - (n+1)/(4n)} \geq N^{2n + 3/2}$'dir, çünkü $n + 1 \leq 2n$. Bu, en çok $1$ olan bir üsle Siegel lemması için yeterince büyüktür. Katsayılara en çok $N^L$ kadar bir ek çarpan gelir ve $N^L \leq e^{LN}$ olur. Böylece önerme, önceki gibi, hepsi birden sıfır olmayan $p(\lambda)$ tam sayılarını verir. @prop:dbak-extrapolation yalnızca bu iki sonucu ve $\varphi_m'$ için olan formülü kullandı, bu yüzden aynı $S_J$ ve $T_J$ ile geçerlidir.

*Son.* @eq:dbak-phi-m-one içinde $m_0 = 0$ alalım, böylece $q_0(\lambda, z) = z^{\lambda_0}$ olur. Sınıflar önceki gibi $\lambda_1, \dots, \lambda_n$ ile oluşturulur. O zaman $\varphi_m(l)$, $l$'ye göre derecesi en çok $L$ olan bir polinom ile $a_C^l$'nin çarpımlarının sınıflar üzerindeki toplamıdır. Bu, $\sum D_i \leq (L + 1)^{n+1} \leq S_{J_1}$ olan bir üstel polinomdur. @lem:dbak-exponential gereğince her $l^{\lambda_0}$ kuvvetinin katsayısı $0$'dır. Bu yüzden @eq:dbak-class her sınıf ve sabit tutulan her $\lambda_0$ için, $m_0 = 0$ ve $\lvert m\rvert \leq T_{J_1}$ olan $\gamma^m$ ile geçerlidir. Gerisi, bir istisna dışında, kesim 1'deki gibidir. $\tau \in \mathbb{Z}^n$, $\ell \in 2\pi i\mathbb{Z}$ olan vektörlerin grubunu üretsin. $\tau = 0$ ise her sınıfın tek bir elemanı vardır ve bütün $p(\lambda)$'lar $0$'dır. Bu yüzden $\tau \neq 0$ olsun. En az bir $r \geq 1$ için $\gamma_r(\tau) \neq 0$ olmasına ihtiyacımız var. Bütün $\gamma_r(\tau)$'ların $0$ olduğunu ya da $n = 1$ olduğunu varsayalım. O zaman $\ell(\tau) = \tau_n\beta_0 + \sum_r\gamma_r(\tau)\log\alpha_r = \tau_n\beta_0$ olur. Ama bir $k$ tam sayısıyla $\ell(\tau) = 2\pi ik$ olur ve $k \neq 0$'dır, çünkü $\ell$ birebirdir. Bu yüzden $\pi = \tau_n\beta_0/(2ik)$ cebirseldir. Bu, Lindemann teoremiyle (@thm:dliu-pi) çelişir. O hâlde böyle bir $r$ vardır, bütün $p(\lambda)$'lar $0$'dır ve çelişki budur.
:::

::: corollary cor:dbak-products (Cebirsel katsayılı formlar) {lean="none: rests on Baker's theorem"}
$\alpha_1, \dots, \alpha_n$, logaritmaları sabit tutulan sıfırdan farklı cebirsel sayılar ve $\beta_1, \dots, \beta_n$ cebirsel olsun. O zaman $\beta_1\log\alpha_1 + \dots + \beta_n\log\alpha_n$ ya $0$'dır ya da aşkındır.
:::

::: proof
Sayı $\Lambda \neq 0$ olsun. $\log\alpha_i$'ler arasından, gerdikleri $\mathbb{Q}$-vektör uzayının bir tabanını seçelim ve $\Lambda$'yı bu tabanın cebirsel katsayılı bir bileşimi olarak yazalım. Katsayıların hepsi birden $0$ değildir. @thm:dbak-homogeneous gereğince $\Lambda$, bir $\beta \cdot 1$ cebirsel sayısına eşit değildir.
:::

Böylece $\pi + \sqrt2\log2$ aşkındır: $\log1 = 2\pi i$ ve $\log2$ alın.

## Sıfır olmamaktan bir alt sınıra

::: remark rem:dbak-first-bound (Baker'ın ilk sınırı)
Şimdi $\alpha_i$'ler sabit, $\beta_i$'ler değişken olmak üzere $\Lambda = \beta_1\log\alpha_1 + \dots + \beta_n\log\alpha_n$ olsun ve $\Lambda$'nın $0$ olmadığını ama çok küçük olduğunu varsayalım. İspatta bir $\log\alpha_n$'nin yerine ötekilerin toplamını koyarız. O zaman $l$'deki değer cebirsel bir sayı değildir, ama böyle bir sayıya yakındır. Her adımda “sıfır”ın yerini “çok küçük” alır ve maksimum ilkesine bir hata terimi eklenir. Artık $N$, $\log B$'nin bir kuvvetidir. Burada $B \geq 2$, $\beta_i$'leri sınırlar. Son çelişki için $\lvert\Lambda\rvert$, yalnızca $n$'ye bağlı bir $k$ üssüyle $e^{-N^k}$'den küçük olmalıdır. Böylece ispat açık bir alt sınır verir.

Baker'ın 1966 tarihli önermesi şudur [@baker1966]. $\log\alpha_1, \dots, \log\alpha_n$ ve $2\pi i$, $\mathbb{Q}$ üzerinde doğrusal bağımsız olsun ve $\kappa > n + 1$ olsun. $\beta_i$'ler, hepsi birden $0$ olmayan ve dereceleri en çok $d$ olan cebirsel sayılar olsun ve ilkel minimal polinomlarının katsayıları mutlak değerce en çok $B$ olsun. O zaman
$$ \lvert\beta_1\log\alpha_1 + \dots + \beta_n\log\alpha_n\rvert > C\,e^{-(\log B)^\kappa} , $$ {#eq:dbak-first-bound}
burada $C > 0$; $n$, $\kappa$, $d$ ve $\log\alpha_i$'lerden hesaplanabilir. İkinci makalede $2\pi i$ üzerindeki koşul gerekmez, ama $\kappa > 2n + 1$ olur [@baker1967]. Masser'ın anı yazısında da kesin koşullar vardır [@masser2021, Kısım 4]. @exr:dbak-two-logs, iki logaritma durumunu daha büyük bir $\kappa$ ile ele alır.
:::

Bu, her $B^{-C}$'den daha zayıftır, çünkü $\kappa > 1$. Ama bilinmeyen bir $B$ üssü içeren bir denklemin bir çözümü, çoğu zaman bir $\delta > 0$ ile $\lvert\Lambda\rvert < e^{-\delta B}$ verir. O zaman $\delta B < (\log B)^\kappa + \log\frac1C$ olur ve $B$ sınırlıdır.

::: check chk:dbak-proof
1. $n = 1$ ve $\log\alpha = i\pi$ ile $\alpha = -1$ olsun. $\ell \in 2\pi i\mathbb{Z}$ olan vektörlerin grubunu ve $\tau$ üretecini bulun.
2. @eq:dbak-vandermonde determinantını $a_1 = 2$ ve $a_2 = 3$ için yazın ve formülü kontrol edin.
3. İspatın 1. kesiminde çok sayıda noktadaki sıfırları nerede, çok sayıda türevi nerede kullanıyoruz?
:::
