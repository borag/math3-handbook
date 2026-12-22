---
title: Bir mertebe 2 noktası olan durumda zayıf Mordell teoremi
source: content/T4-elliptic-curves/04-mordell/05-mord-weak.md
source_hash: "03ad4e60"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{Q}$ üzerindeki her $E$ eliptik eğrisi için $E(\mathbb{Q})/2E(\mathbb{Q})$ grubunun sonlu olduğunu söyleyen teoreme **zayıf Mordell teoremi** (weak Mordell theorem) denir. Bu kısımda teoremi, $E$ eğrisinin mertebesi 2 olan bir rasyonel noktası olduğunda ispatlıyoruz. Araç, $E$ ile ikinci bir eğri arasındaki bir çift dönüşümdür. Bu dönüşümlerin her biri 2 ile çarpmanın işini yarıya indirir.

## Eğri ve eşi

$T = (x_T, 0)$, @eq:mord-integral modelinde mertebesi 2 olan bir rasyonel nokta olsun. $x \mapsto x + x_T$ kaydırması $T$ noktasını $(0, 0)$ noktasına taşır ve katsayıları tam sayı tutar, çünkü $x_T$, monik tam sayı katsayılı $f$ kübiğinin rasyonel bir köküdür, dolayısıyla tam sayıdır. Böylece $E$ eğrisinin şu olduğunu varsayabiliriz:
$$ y^2 = x^3 + ax^2 + bx , \qquad b(a^2 - 4b) \neq 0 , $$ {#eq:mord-two-torsion}
ve $T = (0, 0)$ olur. Diskriminantı $\Delta = 16b^2(a^2 - 4b)$'dir. Eş eğri şudur:
$$ \bar{E} : \ y^2 = x^3 + \bar{a}x^2 + \bar{b}x , \qquad \bar{a} = -2a , \quad \bar{b} = a^2 - 4b . $$
Bu eğri de aynı biçimdedir: $\bar{T} = (0, 0)$ ve $\bar{a}^2 - 4\bar{b} = 16b$'dir. Yani $\bar{b}(\bar{a}^2 - 4\bar{b}) \neq 0$ ve $\bar{E}$ bir eliptik eğridir.

::: proposition prop:mord-two-isogeny (2-izojeni ve duali)
$K$, karakteristiği 2'den farklı bir cisim olsun, $E$ ve $\bar{E}$ yukarıdaki gibi ve $a, b \in K$ olsun. $\phi : E(K) \to \bar{E}(K)$ ve $\psi : \bar{E}(K) \to E(K)$ dönüşümlerini $\phi(O) = \phi(T) = \bar{O}$, $\psi(\bar{O}) = \psi(\bar{T}) = O$ ve diğer noktalarda şöyle tanımlayın:
$$ \phi(x, y) = \Bigl(\frac{y^2}{x^2}, \frac{y(x^2 - b)}{x^2}\Bigr) , \qquad \psi(\bar{x}, \bar{y}) = \Bigl(\frac{\bar{y}^2}{4\bar{x}^2}, \frac{\bar{y}(\bar{x}^2 - \bar{b})}{8\bar{x}^2}\Bigr) . $$
O zaman:

(a) $\phi$ ve $\psi$ grup homomorfizmalarıdır;

(b) $\psi \circ \phi$, $E(K)$ üzerinde 2 ile çarpmadır ve $\phi \circ \psi$, $\bar{E}(K)$ üzerinde 2 ile çarpmadır;

(c) $\ker \phi = \{O, T\}$ ve $\ker \psi = \{\bar{O}, \bar{T}\}$.
:::

::: proof
$x = 0$ olan tek afin nokta $T$ olduğundan formüller anlamlıdır. $\bar{x} = y^2/x^2 = x + a + b/x$ olsun. O zaman
$$ (\bar{x} - a)^2 - 4b = \Bigl(x - \frac{b}{x}\Bigr)^2 = \frac{(x^2 - b)^2}{x^2} , $$
ve $\bar{x}^3 + \bar{a}\bar{x}^2 + \bar{b}\bar{x} = \bar{x}((\bar{x} - a)^2 - 4b) = y^2(x^2 - b)^2/x^4$ olur. Bu $\bar{y}^2$ değeridir, yani $\phi(P)$ noktası $\bar{E}$ üzerindedir.

*(c) maddesi.* $P \neq T$ olan bir afin nokta bir afin noktaya gider, dolayısıyla $\ker \phi = \{O, T\}$ olur. Aynısı $\psi$ için de geçerlidir.

*$\phi$ için (a) maddesi.* @exr:glaw-collinear-sum gereğince, $P_1$, $P_2$, $P_3$ bir doğrunun katlılıkla sayılan üç noktası olduğunda $\phi(P_1) + \phi(P_2) + \phi(P_3) = \bar{O}$ olduğunu göstermek yeterlidir. Üç durum vardır.

(i) $O$ noktasından geçen doğrular. Bunlar $P + (-P) + O$ ve $O + O + O$ verir. $\bar{x}$, $y$'nin çift fonksiyonu, $\bar{y}$ ise $y$'nin tek fonksiyonu olduğundan $\phi(-P) = -\phi(P)$'dir.

(ii) $T$ noktasından geçen $y = \lambda x$ doğruları. Diğer iki nokta $x^2 + (a - \lambda^2)x + b = 0$ denklemini sağlar, dolayısıyla $x_1x_2 = b$ olur ve ikisinde de $\bar{x} = \lambda^2$ olur. İlk noktada $\bar{y} = (y/x)(x - b/x) = \lambda(x_1 - x_2)$ olduğundan $\phi(P_2) = -\phi(P_1)$ olur.

(iii) $\nu \neq 0$ olan $y = \lambda x + \nu$ doğruları. $x_i$ değerleri
$$ x^3 + (a - \lambda^2)x^2 + (b - 2\lambda\nu)x - \nu^2 , $$
polinomunun kökleridir, dolayısıyla $x_1x_2x_3 = \nu^2 \neq 0$ olur. $u_i = y_i/x_i = \lambda + \nu/x_i$ olsun. $x = \nu/(u - \lambda)$ yerine konunca, $u_i$ değerlerinin şu polinomun kökleri olduğu görülür:
$$ g(u) = \nu u^3 - (b + \lambda\nu)u^2 + (2b\lambda - a\nu)u + (a\lambda\nu - b\lambda^2 - \nu^2) . $$
Şimdi $\phi(P_i) = (u_i^2, u_i(x_i - b/x_i))$ olur. $\bar{\lambda} = (\lambda\nu - b)/\nu$ ve $\bar{\nu} = (\nu^2 - a\lambda\nu + b\lambda^2)/\nu$ olsun. $g(u_i) = 0$ kullanılarak yapılan bir hesap $u_i(x_i - b/x_i) = \bar{\lambda}u_i^2 + \bar{\nu}$ verir. Yani üç $\phi(P_i)$ noktası $\bar{y} = \bar{\lambda}\bar{x} + \bar{\nu}$ doğrusu üzerindedir. Bu noktaların $\bar{x}$ değerleri, katlılıkla birlikte, $G(\bar{x}) = \bar{x}^3 + \bar{a}\bar{x}^2 + \bar{b}\bar{x} - (\bar{\lambda}\bar{x} + \bar{\nu})^2$ polinomunun kökleridir, çünkü
$$ \nu^2\,G(u^2) = -g(u)\,g(-u) = \nu^2 \prod_i (u^2 - u_i^2) . $$
Böylece $\phi(P_i)$ noktaları $\bar{E}$ üzerinde bir doğrunun üç noktasıdır ve toplamları $\bar{O}$ olur.

*$\psi$ için (a) maddesi.* Aynı yöntemi $\bar{E}$ eğrisine uygulayın. Bu, $y^2 = x^3 + 4ax^2 + 16bx$ eğrisine bir dönüşüm verir ve izin verilebilir $(x, y) \mapsto (x/4, y/8)$ değişken dönüşümü bu eğriyi $E$ eğrisine götürür. Bileşke $\psi$ dönüşümüdür ve homomorfizmaların bileşkesidir.

*(b) maddesi.* @eq:mord-two-torsion üzerinde ikiye katlama, teğet formülüyle $x(2P) = (x^2 - b)^2/(4y^2)$ verir. Formüller $x(\psi(\phi(P))) = \bar{y}^2/(4\bar{x}^2) = (x^2 - b)^2/(4y^2)$ değerini de verir. $y$ koordinatları da aynıdır: $y^2 = x^3 + ax^2 + bx$ kullanıldıktan sonra ikisi de
$$ \frac{(x^2 - b)(x^4 + 2ax^3 + 6bx^2 + 2abx + b^2)}{8y^3} $$
değerine eşittir. $O$, $T$ ve $y = 0$ olan noktalar iki tarafta da $O$ noktasına gider. $\bar{E}$ üzerindeki aynı hesap $\phi \circ \psi = 2$ verir.
:::

$\phi$ dönüşümü $E$ eğrisinin *2-izojenisidir* ve $\psi$ onun dualidir. Bölüm 5 rankları bunlarla hesaplar, Bölüm 9 ise onları izojenilerin genel teorisine yerleştirir (@fig:mord-isogeny).

::: figure fig:mord-isogeny {fig=t4-mord-isogeny width=0.95}
Gerçek noktalar üzerinde $E : y^2 = x^3 - x$ eğrisinden $\bar{E} : y^2 = x^3 + 4x$ eğrisine 2-izojeni $\phi$ ve geri dönen duali $\psi$. $P = (2, \sqrt{6})$ noktası $\phi(P) = (\tfrac32, \tfrac54\sqrt{6})$ noktasına gider ve $\psi$ onu $x = \tfrac{25}{24}$ olan $2P$ noktasına getirir. $\phi$ dönüşümü $T = (0, 0)$ noktasını $\bar{O}$ noktasına, $\psi$ ise $\bar{T}$ noktasını $O$ noktasına gönderir.
:::

## Kare sınıflarına dönüşüm

Sıfırdan farklı rasyonel sayıların kareler modülündeki grubunu $\mathbb{Q}^\times/\mathbb{Q}^{\times 2}$ ile gösterin. Her sınıf tek bir karesiz tam sayı içerir, dolayısıyla sınıflar $\pm 1, \pm 2, \pm 3, \pm 5, \pm 6, \dots$ sayılarıdır. Her elemanın mertebesi 1 ya da 2'dir.

::: proposition prop:mord-alpha-hom (Alfa dönüşümü)
$E$, $\mathbb{Q}$ üzerinde @eq:mord-two-torsion eğrisi olsun, $\Gamma = E(\mathbb{Q})$ ve $\bar{\Gamma} = \bar{E}(\mathbb{Q})$ olsun. $\alpha : \Gamma \to \mathbb{Q}^\times/\mathbb{Q}^{\times 2}$ dönüşümünü şöyle tanımlayın:
$$ \alpha(O) = 1 , \qquad \alpha(T) = b , \qquad \alpha(x, y) = x \quad \text{şu koşulda: } x \neq 0 , $$
her değer kareler modülünde alınır. O zaman $\alpha$ bir homomorfizmadır ve çekirdeği $\psi(\bar{\Gamma})$'dır.
:::

::: proof
Kareler modülünde sınıfların mertebesi 1 ya da 2'dir ve $\alpha(-P) = \alpha(P)$ olur. Dolayısıyla @exr:glaw-collinear-sum gereğince, bir doğrunun üç noktası için $\alpha(P_1)\alpha(P_2)\alpha(P_3) = 1$ olduğunu göstermek yeterlidir. $O$ noktasından geçen doğrular, çarpımı $x^2$ olan $P, -P, O$ ya da çarpımı $b^2$ olan $T, T, O$ verir. $y = \lambda x$ doğrusu $E$ ile $x_1x_2 = b \neq 0$ olan iki noktada daha kesişir, dolayısıyla çarpım $b \cdot b$ olur. $\nu \neq 0$ olan $y = \lambda x + \nu$ doğrusu $T$ noktasından geçmez ve $x_1x_2x_3 = \nu^2$ olur. Her durumda çarpım bir karedir.

Çekirdek için, $\psi(\bar{x}, \bar{y})$ noktasının ilk koordinatı olan $(\bar{y}/2\bar{x})^2$ bir karedir. Bu nokta yalnızca $\bar{y} = 0$ ve $\bar{x}^2 + \bar{a}\bar{x} + \bar{b} = 0$ olduğunda $T$'ye eşittir; bu denklemin diskriminantı $16b$ olduğundan o zaman $b$ bir karedir. Tersine, $\alpha(P) = 1$ olsun. $P = T$ ise $b = w^2$ olur ve $\psi(a + 2w, 0) = T$ olur. $P = (x, y)$ ve $x = w^2$, $w \neq 0$ ise şunları tanımlayın:
$$ \bar{x} = 2w^2 + a + \frac{2y}{w} , \qquad \bar{y} = 2w\bar{x} . $$
$y^2 = x^3 + ax^2 + bx$ ile yapılan bir hesap $(\bar{x}, \bar{y})$ noktasının $\bar{E}$ üzerinde olduğunu ve $\psi(\bar{x}, \bar{y}) = (x, y)$ olduğunu gösterir. Burada $\bar{x} \neq 0$ olur, çünkü $\bar{x} = 0$, $a^2 = 4b$ olmasını gerektirirdi.
:::

$\bar{E}$ üzerindeki aynı kurgu, çekirdeği $\phi(\Gamma)$ olan $\bar{\alpha} : \bar{\Gamma} \to \mathbb{Q}^\times/\mathbb{Q}^{\times 2}$ dönüşümünü verir.

::: proposition prop:mord-alpha-image (Alfanın görüntüsü)
@prop:mord-alpha-hom önermesinde $a, b \in \mathbb{Z}$ alın. $\alpha(\Gamma)$ içindeki her sınıf, $b$'yi bölen ve işareti herhangi olan karesiz bir $d$ tam sayısı için kareler modülünde $d$ sınıfıdır. Yani $\alpha(\Gamma)$ kümesinin en çok $2^{k + 1}$ elemanı vardır; burada $k$, $b$'yi bölen asal sayıların sayısıdır.
:::

::: proof
$O$ ve $T$ için bu doğrudur. $P = (x, y)$ ve $x \neq 0$ olsun, @lem:mord-shape gereğince $x = m/e^2$ ve $y = n/e^3$ yazın. $x$'in sınıfı $m$'nin sınıfıdır; $d$, $m$'nin karesiz kısmı olsun, yani $m = dM^2$. Denklemi $e^6$ ile çarpmak şunu verir:
$$ n^2 = m(m^2 + ame^2 + be^4) . $$
$p$, $d$'yi bölen ama $b$'yi bölmeyen bir asal olsun. O zaman $p$'nin $m$'deki üssü tek sayıdır ve $p$, $e$'yi bölmez. Dolayısıyla $p$, $p$ modülünde $be^4$'e denk olan $m^2 + ame^2 + be^4$ sayısını bölmez. O zaman $n^2$ içinde $p$'nin üssü tek sayıdır ve bu imkânsızdır. Yani $d$'nin her asal çarpanı $b$'yi böler.
:::

İspat, görüntüyü nasıl arayacağımızı da söyler. Her aday $d$ için $m = dM^2$ alın. O zaman denklem
$$ N^2 = dM^4 + aM^2e^2 + \frac{b}{d}e^4 , $$ {#eq:mord-quartic}
olur ve $M \neq 0$, $e > 0$ olan bir tam sayı çözümü, $\alpha = d$ olan $(dM^2/e^2, dMN/e^3)$ noktasını verir.

::: algorithm alg:mord-alpha (Arama ile alfanın görüntüsü)
Girdi: $b(a^2 - 4b) \neq 0$ olan $a$, $b$ tam sayıları ve bir arama sınırı $B$.
1. $\text{hit} \gets \{1, b\}$ kareler modülünde, $O$ ve $T$ noktalarının sınıfları
2. $b$'nin karesiz her $d > 0$ böleni ve her $\pm d$ işareti için:
3. $1 \leq M, e \leq B$ için: @eq:mord-quartic denkleminin bir tam sayı $N$ çözümü varsa $d$ değerini hit kümesine ekleyin
4. hit kümesini döndürün
:::

Aramanın kaçırdığı bir aday, sınırın ötesindeki bir noktayla yine de görüntüde olabilir. Bölüm 5 bazı adayların olmadığını ispatlayan yerel testler ekler.

```go file=examples/T4/height/alpha.go region=alpha
// Image finds the classes d among the candidates that alpha hits, by the
// points O, T and a search for N^2 = d M^4 + a M^2 e^2 + (b/d) e^4 with
// 1 <= M, e <= bound, which gives the point (d M^2/e^2, d M N/e^3).
func Image(E *ellcurve.Curve[*big.Rat], bound int64) ([]int64, error) {
    a, b, err := TwoIsogenyForm(E)
    if err != nil {
        return nil, err
    }
    hit := []int64{1, Squarefree(big.NewRat(b, 1))}
    for _, d := range Candidates(b) {
        for M := int64(1); M <= bound && !slices.Contains(hit, d); M++ {
            for e := int64(1); e <= bound; e++ {
                N2 := d*M*M*M*M + a*M*M*e*e + (b/d)*e*e*e*e
                if N := isqrt(N2); N >= 0 && N*N == N2 {
                    hit = append(hit, d)
                    break
                }
            }
        }
    }
    slices.Sort(hit)
    return slices.Compact(hit), nil
}
```

## Zayıf teorem ve indeks formülü

::: theorem thm:mord-weak (Mertebesi 2 olan bir nokta varken zayıf Mordell teoremi)
$E$, $a, b \in \mathbb{Z}$ olan @eq:mord-two-torsion eğrisi olsun. O zaman $E(\mathbb{Q})/2E(\mathbb{Q})$ sonludur ve
$$ [\Gamma : 2\Gamma] \leq |\alpha(\Gamma)|\,|\bar{\alpha}(\bar{\Gamma})| . $$
:::

::: proof
$\psi(\phi(P)) = 2P$ olduğundan $2\Gamma = \psi(\phi(\Gamma)) \subseteq \psi(\bar{\Gamma}) \subseteq \Gamma$ olur, yani $[\Gamma : 2\Gamma] = [\Gamma : \psi(\bar{\Gamma})]\,[\psi(\bar{\Gamma}) : \psi(\phi(\Gamma))]$ olur. İlk çarpan, @prop:mord-alpha-hom ve izomorfizma teoremi gereğince $|\alpha(\Gamma)|$ değerindedir. $\psi$ dönüşümü $\bar{\Gamma}$ kümesini $\psi(\bar{\Gamma})$ üzerine ve $\phi(\Gamma)$ kümesini $2\Gamma$ üzerine gönderir, dolayısıyla ikinci çarpan en çok $[\bar{\Gamma} : \phi(\Gamma)] = |\bar{\alpha}(\bar{\Gamma})|$ olur. İki görüntü de @prop:mord-alpha-image gereğince sonludur.
:::

Şimdi mertebesi 2 olan bir rasyonel noktası bulunan, $\mathbb{Q}$ üzerindeki her eğri için Mordell teoremi geçerlidir. Eğriyi @eq:mord-two-torsion biçimine getirin. Naif yükseklik, @prop:mord-finite-height ve @thm:mord-height-lemmas gereğince @thm:mord-descent teoreminin (a)'dan (c)'ye kadarki özelliklerine sahiptir ve @thm:mord-weak teoremi (d) özelliğini verir.

@thm:mord-weak teoreminin sınırı bir çarpan kaybeder; kesin sayım bunu geri kazandırır. $\Gamma[2]$, $2P = O$ olan $P$ noktalarını göstersin.

::: proposition prop:mord-index-formula (İndeks formülü)
$E$, $a, b \in \mathbb{Z}$ olan ve rankı $r$ olan @eq:mord-two-torsion eğrisi olsun. $a^2 - 4b$ bir kare ise $\varepsilon = 1$, değilse $\varepsilon = 2$ alın. O zaman
$$ [\Gamma : 2\Gamma] = \frac{|\alpha(\Gamma)|\,|\bar{\alpha}(\bar{\Gamma})|}{\varepsilon} , \qquad 2^r = \frac{|\alpha(\Gamma)|\,|\bar{\alpha}(\bar{\Gamma})|}{4} . $$
:::

::: proof
@thm:mord-weak ispatındaki gibi $[\Gamma : 2\Gamma] = |\alpha(\Gamma)|\,[\psi(\bar{\Gamma}) : \psi(\phi(\Gamma))]$ olur. $\bar{\Gamma} \to \psi(\bar{\Gamma})/\psi(\phi(\Gamma))$ dönüşümü örtendir ve çekirdeği $\phi(\Gamma) + \{\bar{O}, \bar{T}\}$ kümesidir. Dolayısıyla ikinci çarpan, $\bar{T}$ noktasının $\phi(\Gamma)$ içinde olup olmamasına göre $|\bar{\alpha}(\bar{\Gamma})|$ değerinin 1'e ya da 2'ye bölünmesidir. Şimdi $\bar{T} = \phi(x, 0)$ olur; burada $x \neq 0$, $x^2 + ax + b$ polinomunun rasyonel bir köküdür ve bu kök ancak ve ancak $a^2 - 4b$ bir kare ise vardır. Bu, ilk formülü verir.

İkincisi için $\Gamma \cong \mathbb{Z}^r \times F$ yazın, burada $F$ sonludur. O zaman $\Gamma/2\Gamma \cong (\mathbb{Z}/2\mathbb{Z})^r \times F/2F$ olur. Sonlu $F$ grubunda 2 ile çarpmanın çekirdeği ve eş çekirdeği aynı büyüklüktedir, dolayısıyla $|F/2F| = |\Gamma[2]|$ olur. Mertebesi 2 olan noktalar $T$ ve $x^2 + ax + b$ polinomunun kökleridir, yani $|\Gamma[2]| = 4/\varepsilon$ olur. Buradan $2^r \cdot 4/\varepsilon = |\alpha(\Gamma)|\,|\bar{\alpha}(\bar{\Gamma})|/\varepsilon$ elde edilir.
:::

::: example ex:mord-x3-minus-2x (Rankı 1 olan bir eğri)
$y^2 = x^3 - 2x$ eğrisini alın, yani $a = 0$ ve $b = -2$. $\alpha$ için adaylar $\pm 1$ ve $\pm 2$ sınıflarıdır. Dördü de elde edilir: $\alpha(T) = -2$, $\alpha(-1, 1) = -1$ ve $\alpha(2, 2) = 2$. Eşi $\bar{E} : y^2 = x^3 + 8x$ eğrisidir. $\bar{x} < 0$ için $\bar{x}(\bar{x}^2 + 8)$ değeri negatiftir ve $\bar{y}^2$ olamaz, dolayısıyla $-1$ ve $-2$ sınıfları elde edilmez. $\bar{\alpha}(\bar{T}) = 8 = 2$ sınıfı elde edilir. Yani $|\alpha(\Gamma)| = 4$, $|\bar{\alpha}(\bar{\Gamma})| = 2$ ve $2^r = 4 \cdot 2/4 = 2$ olur. Rank 1'dir.
:::

Burada $a^2 - 4b = 8$ bir kare değildir, dolayısıyla $\varepsilon = 2$ ve $[\Gamma : 2\Gamma] = 8/2 = 4$ olur. $y^2 = x^3 - x$ eğrisinde $\alpha$'nın görüntüsü @fig:mord-alpha içinde çizilmiştir.

::: figure fig:mord-alpha {fig=t4-mord-alpha width=0.9}
$y^2 = x^3 - x$ eğrisinde $\alpha$ dönüşümü. $O$, $(0, 0)$, $(1, 0)$ ve $(-1, 0)$ rasyonel noktaları $1$ ve $-1$ sınıflarına gider. Adaylar $b = -1$ sayısının $\pm 1$ bölenlerinin sınıflarıdır ve $\pm 2$ ile $\pm 3$ gibi diğer sınıflar elde edilemez.
:::

::: check chk:mord-weak
1. $y^2 = x^3 - 2x$ eğrisinde $\phi(-1, 1)$ noktasını hesaplayın ve $\bar{E}$ üzerinde olduğunu kontrol edin.
2. $b = 6$ iken $\alpha$ için adayları listeleyin.
3. $y^2 = x^3 - 2x$ eğrisinde $\alpha(2, 2)\,\alpha(-1, 1) = \alpha(T)$ eşitliği neden doğrudur?
:::
