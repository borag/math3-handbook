---
title: Baker'ın yardımcı fonksiyonu
source: content/T8-diophantine-approximation/06-linear-forms-in-logarithms/03-dbak-auxiliary.md
source_hash: "7109183e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Gelfond'un tek değişkenli fonksiyonu iki logaritmayı ele alır. $n$ logaritma için onun yerini ne alır? Baker'ın 1966'daki cevabı, yalnızca köşegen üzerinde kullanılan, $n - 1$ değişkenli bir fonksiyondu. Önce @thm:dbak-homogeneous ifadesini $1$ sayısı olmadan ispatlıyoruz. $1$ sayısını içeren durum @sec:dbak-proof kısmında gelir.

## Varsayım ve sabitler

$\log\alpha_1, \dots, \log\alpha_n$ sayıları $\mathbb{Q}$ üzerinde doğrusal bağımsız olsun ve hepsi birden sıfır olmayan cebirsel katsayılı bir doğrusal bileşimin $0$ olduğunu varsayalım. Hiçbir $\log\alpha_i$ sayısı $0$ değildir, dolayısıyla $n \geq 2$ olur. $\alpha_i$ sayılarını son katsayı sıfır olmayacak şekilde numaralandırır ve bu katsayıya böleriz. Bu, şu eşitliği sağlayan $\beta_1, \dots, \beta_{n-1}$ cebirsel sayılarını verir:
$$ \beta_1\log\alpha_1 + \dots + \beta_{n-1}\log\alpha_{n-1} = \log\alpha_n . $$ {#eq:dbak-relation}
$K \subset \mathbb{C}$ bütün $\alpha_i$ ve $\beta_r$ sayılarını içeren bir sayı cismi, $d$ onun derecesi olsun; $D \geq 1$ de bütün $D\alpha_i$ ve $D\beta_r$ sayılarını cebirsel tam sayı yapan bir tam sayı olsun.

İspatın bir $N$ parametresi vardır; bu, büyük bir tam sayıdır. Baker ona $h$ der, ama burada $h$ yüksekliktir. Bu kısımda ve sonraki iki kısımda $c$, yalnızca $n$'ye, $K$ ve $D$'ye, ayrıca $\alpha_i$ ile $\beta_r$ sayılarına ve logaritmalara bağlı olan bir $c \geq 1$ sayısını gösterir. Hiçbir zaman $N$'ye ya da bir indise bağlı değildir. Değeri bir formülden ötekine değişebilir. *Büyük* $N$ için verilen bir önerme, böyle bir sayının üstündeki bütün $N$'ler için geçerlidir.

İspatın dört adımı vardır.

1. *Yardımcı fonksiyon.* Siegel lemması, çok büyük olmayan tam sayı katsayılı bir üsteller toplamı olan $\Phi \neq 0$ fonksiyonunu verir. $\Phi$'nin birçok türevi, $1 \leq l \leq N$ için $(l, \dots, l)$ noktalarında sıfır olur.
2. *Küçük.* Maksimum ilkesi gereğince, birçok sıfırı olan bir fonksiyon bu sıfırların yakınında, başka $(l, \dots, l)$ noktalarında da, küçüktür.
3. *Sıfır.* Fonksiyonun oradaki değerleri, bilinen bir çarpan farkıyla cebirsel sayılardır. Liouville eşitsizliği, bu değerlerin ya $0$ olduğunu ya da o kadar küçük olmadığını söyler. Demek ki $0$'dırlar. Adım 2 ve 3 birçok kez tekrarlanır.
4. *Sıfır değil.* Sonunda katsayılardan daha çok sıfır vardır. $0$ olmayan bir determinant, bütün katsayıların $0$ olduğunu gösterir; bu bir çelişkidir.

## Fonksiyon

$L = \lfloor N^{2 - 1/(4n)}\rfloor$ olsun. $\lambda = (\lambda_1, \dots, \lambda_n)$ indisi, $0 \leq \lambda_i \leq L$ koşulunu sağlayan $(L + 1)^n$ tam sayı vektörünü tarar. Bir $\lambda \in \mathbb{Z}^n$ vektörü için şunları tanımlayalım:
$$ \ell(\lambda) = \sum_{i=1}^n\lambda_i\log\alpha_i, \qquad \gamma_r(\lambda) = \lambda_r + \lambda_n\beta_r \quad (1 \leq r \leq n - 1) . $$ {#eq:dbak-gamma}
@eq:dbak-relation gereğince $\ell(\lambda) = \sum_{r=1}^{n-1}\gamma_r(\lambda)\log\alpha_r$ olur. $p(\lambda)$ tam sayılarını alalım ve şunu tanımlayalım:
$$ \Phi(z_1, \dots, z_{n-1}) = \sum_\lambda p(\lambda)\exp\Bigl(\sum_{r=1}^{n-1}\gamma_r(\lambda)z_r\log\alpha_r\Bigr) . $$ {#eq:dbak-phi}
$z_1 = \dots = z_{n-1} = z$ köşegeni üzerinde üs $\ell(\lambda)z$ olur. Dolayısıyla bir $z = l$ tam sayısında değer $\sum_\lambda p(\lambda)\alpha_1^{\lambda_1l}\cdots\alpha_n^{\lambda_nl}$ olur ve bu, $K$'nin bir elemanıdır. Demek ki bağıntı, $n - 1$ değişkenin $n$ sayının hepsinin kuvvetlerini üretmesini sağlar. $n = 2$ için bu, Gelfond'un ispatındaki fonksiyondur.

Peki türevler? $m_r \geq 0$ tam sayılarıyla $m = (m_1, \dots, m_{n-1})$ için $\lvert m\rvert = m_1 + \dots + m_{n-1}$ ve $\gamma(\lambda)^m = \gamma_1(\lambda)^{m_1}\cdots\gamma_{n-1}(\lambda)^{m_{n-1}}$ yazalım. Her $\partial/\partial z_r$ türevi bir terimi $\gamma_r(\lambda)\log\alpha_r$ ile çarpar. Bu yüzden şu tek değişkenli fonksiyonları tanımlarız:
$$ \varphi_m(z) = \sum_\lambda p(\lambda)\gamma(\lambda)^me^{\ell(\lambda)z} , $$ {#eq:dbak-phi-m}
ve köşegen üzerinde şu eşitlik geçerlidir:
$$ \frac{\partial^{\lvert m\rvert}\Phi}{\partial z_1^{m_1}\cdots\partial z_{n-1}^{m_{n-1}}}(z, \dots, z) = (\log\alpha_1)^{m_1}\cdots(\log\alpha_{n-1})^{m_{n-1}}\,\varphi_m(z) . $$ {#eq:dbak-derivatives}
$\varphi_m$ içinde logaritmaların kuvvetleri bölünerek atılmıştır ve $\varphi_m(l)$ sayıları ispatın cebirsel sayılarıdır. @eq:dbak-phi-m ve $\ell = \sum\gamma_r\log\alpha_r$ eşitliklerinden şunu da elde ederiz:
$$ \varphi_m' = \sum_{r=1}^{n-1}\log\alpha_r \cdot \varphi_{m + e_r} , $$ {#eq:dbak-phi-prime}
burada $e_r$, $r$ numaralı birim vektördür.

::: lemma lem:dbak-values (Değerlerin büyüklüğü ve aritmetiği) {lean="none: a step of the proof on paper"}
$N$ büyük olsun, bütün $\lambda$'lar için $\lvert p(\lambda)\rvert \leq e^{N^3}$ olsun ve $\lvert m\rvert \leq N^2$ olsun.

1. $\lvert\varphi_m(z)\rvert \leq \exp\bigl(c(N^3 + L\lvert z\rvert)\bigr)$ eşitsizliği bütün $z \in \mathbb{C}$ için geçerlidir.
2. Bir $l \geq 0$ tam sayısı için $\varphi_m(l)$ sayısı $K$'dedir ve $D^{\lvert m\rvert + nLl}\varphi_m(l)$ bir cebirsel tam sayıdır.
3. Bir $l \geq 0$ tam sayısı için ya $\varphi_m(l) = 0$ ya da $\lvert\varphi_m(l)\rvert \geq \exp\bigl(-c(N^3 + Ll)\bigr)$ olur.
:::

::: proof
(1) $(L + 1)^n \leq e^{N^3}$ terim vardır. $\lvert\gamma_r(\lambda)\rvert \leq cL$ olduğundan $\lvert\gamma(\lambda)^m\rvert \leq (cL)^{N^2} \leq e^{cN^3}$ olur; ayrıca $\lvert e^{\ell(\lambda)z}\rvert \leq e^{cL\lvert z\rvert}$ olur.

(2) Burada $e^{\ell(\lambda)l} = \alpha_1^{\lambda_1l}\cdots\alpha_n^{\lambda_nl}$ olur. Bu, $\lambda_1l + \dots + \lambda_nl \leq nLl$ tane $\alpha_i$ çarpanının çarpımıdır. $\gamma(\lambda)^m$ sayısı $\lvert m\rvert$ çarpanın çarpımıdır ve $D\gamma_r(\lambda)$ bir cebirsel tam sayıdır.

(3) Madde 1'deki kestirim $\varphi_m(l)$'nin her eşleniği için de geçerlidir: $\alpha_i$ ve $\beta_r$ sayılarının yerine, $K$'nin bir gömmesi altındaki görüntülerini koyun; bunlar $c$ ile sınırlıdır. Dolayısıyla $\varphi_m(l)$'nin evi en çok $\exp(c(N^3 + Ll))$ olur. Madde 2 ve @lem:dgsc-liouville ile, sıfırdan farklı bir değer $\lvert\varphi_m(l)\rvert \geq (D^{N^2 + nLl})^{-d}\exp(-c(N^3 + Ll))$ eşitsizliğini sağlar ve ilk çarpan aynı biçimdedir.
:::

::: proposition prop:dbak-auxiliary (Yardımcı fonksiyon) {lean="none: a step of the proof on paper"}
Büyük $N$ için, hepsi birden sıfır olmayan ve $\lvert p(\lambda)\rvert \leq e^{N^3}$ koşulunu sağlayan öyle $p(\lambda)$ tam sayıları vardır ki şu geçerlidir:
$$ \varphi_m(l) = 0 \qquad\text{şu değerler için: } \lvert m\rvert \leq N^2 \text{ ve } 1 \leq l \leq N . $$ {#eq:dbak-first-zeros}
Bu katsayılarla $\Phi$ fonksiyonu sıfır fonksiyonu değildir. Mertebesi en çok $N^2$ olan bütün türevleri, $1 \leq l \leq N$ için $(l, \dots, l)$ noktalarında sıfır olur.
:::

::: proof
*Sayma.* $\lvert m\rvert \leq N^2$ koşulunu sağlayan $m$ vektörlerinin sayısı en çok $(N^2 + 1)^{n-1} \leq 2^{n-1}N^{2n-2}$ olur. Dolayısıyla @eq:dbak-first-zeros en çok $M = 2^{n-1}N^{2n-1}$ denklem içerir. Bilinmeyenlerin sayısı $(L + 1)^n > N^{2n - 1/4}$ olur. Bu sayı, $N^{3/4} \geq 2^nd$ olur olmaz en az $2dM$ olur.

*Katsayılar.* $(m, l)$ için olan denklemi $D^{\lvert m\rvert + nLl}$ ile çarpın. @lem:dbak-values içindeki madde 2 gereğince katsayıları $K$'nin cebirsel tam sayıları olur. Bir katsayının evi en çok $A = \exp\bigl(c(N^2\log N + LN)\bigr)$ olur, çünkü $\gamma_r$ ve $\alpha_i$ çarpanları ile bunların eşlenikleri sırasıyla en çok $cL$ ve $c$ olur. $LN \leq N^{3 - 1/(4n)}$ olduğundan, büyük $N$ için $A \leq \exp(cN^{3 - 1/(4n)})$ olur.

*Siegel lemması.* @cor:dgsc-siegel-number-field gereğince, hepsi birden sıfır olmayan tam sayılarla bir çözüm vardır. Buradaki üs $dM/((L + 1)^n - dM) \leq 1$ olur. Dolayısıyla $\lvert p(\lambda)\rvert \leq c(L + 1)^nA \leq \exp(cN^{3 - 1/(4n)})$ olur. Büyük $N$ için bu en çok $e^{N^3}$ olur.

*Sıfır fonksiyonu değil.* Farklı $\lambda$'ların $(\gamma_1(\lambda), \dots, \gamma_{n-1}(\lambda))$ üs vektörleri, @lem:dbak-exponents gereğince farklıdır. Farklı $a$ vektörleri için $\exp(\sum a_rz_r)$ fonksiyonları doğrusal bağımsızdır. Gerçekten de, bir $z_r = s_rz$ doğrusu üzerinde $\sum a_rs_r$ sayıları uygun bir $s$ için birbirinden farklıdır ve üsleri farklı olan tek değişkenli üsteller bağımsızdır. Önermenin son ifadesi @eq:dbak-derivatives eşitliğidir.
:::

::: lemma lem:dbak-exponents (Farklı vektörler farklı üsler verir) {lean="none: a step of the proof on paper"}
$\tau \in \mathbb{Z}^n$ olsun ve $1 \leq r \leq n - 1$ için $\gamma_r(\tau) = 0$ olsun. O zaman $\tau = 0$ olur.
:::

::: proof
Varsayım $\ell(\tau) = \sum_r\gamma_r(\tau)\log\alpha_r = 0$ verir. Bu, $\log\alpha_i$ sayıları arasında $\tau_i$ tam sayı katsayılı bir bağıntıdır, dolayısıyla bütün $\tau_i$ sayıları $0$'dır. $\tau = \lambda - \lambda'$ için üsler hakkındaki ifadeyi elde ederiz.
:::

Bu, $\mathbb{Q}$ üzerinde bağımsızlığın kullanıldığı iki yerden ilkidir.

::: example ex:dbak-counting (İki ve üç logaritma için sayım)
$n = 2$ için $L \approx N^{15/8}$ olur. Yaklaşık $N^{15/4}$ bilinmeyen ve $K$ üzerinde en çok $2N^3$ denklem vardır. $n = 3$ için $L \approx N^{23/12}$ olur; yaklaşık $N^{23/4}$ bilinmeyen ve en çok $4N^5$ denklem vardır. Her iki durumda da bilinmeyenlerin sayısı, bir sabit farkıyla, $N^{3/4}$ çarpanı kadar daha büyüktür. Daha büyük bir $L$ daha çok bilinmeyen verirdi, ama @lem:dbak-values içindeki $L\lvert z\rvert$ terimi sonraki kısımda aleyhimize çalışır.
:::

::: check chk:dbak-auxiliary
1. $n = 3$, $L = 1$ ve $p(1, 0, 1) = 1$ ile $p(0, 1, 0) = -1$ dışında $0$ olan katsayılar için $\Phi$'yi yazın.
2. Soru 1'deki fonksiyon için $\varphi_m(l)$'yi $m = (1, 0)$ alarak hesaplayın. Onu hangi cisim içerir?
3. @prop:dbak-auxiliary ispatında neden yalnızca $M$'den çok bilinmeyen değil de $2dM$ bilinmeyen istiyoruz?
:::
