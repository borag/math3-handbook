---
title: "Çözümler"
source: content/A8-representations-of-finite-groups/08-symmetric-group/solutions.md
source_hash: "b1f6a485"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Kendinizi sınayın

::: answer chk:symr-opening
1. Bölüntüler $(6)$, $(5, 1)$, $(4, 2)$, $(4, 1, 1)$, $(3, 3)$, $(3, 2, 1)$, $(3, 1^3)$, $(2, 2, 2)$, $(2, 2, 1, 1)$, $(2, 1^4)$ ve $(1^6)$'dır. Bu tiplerden permütasyonlar $(1\ 2\ 3\ 4\ 5\ 6)$, $(1\ 2\ 3\ 4\ 5)$, $(1\ 2\ 3\ 4)(5\ 6)$, $(1\ 2\ 3\ 4)$, $(1\ 2\ 3)(4\ 5\ 6)$, $(1\ 2\ 3)(4\ 5)$, $(1\ 2\ 3)$, $(1\ 2)(3\ 4)(5\ 6)$, $(1\ 2)(3\ 4)$, $(1\ 2)$ ve $1$'dir.
2. Burada $m_3 = 1$ ve $m_1 = 3$'tür, dolayısıyla $z_{(3, 1^3)} = 3 \cdot 1! \cdot 1^3 \cdot 3! = 18$ olur. $(1\ 2\ 3)$'ün sınıfında $720/18 = 40$ eleman vardır.
3. $(4, 2, 1)$'in sütunlarının uzunlukları $3, 2, 1, 1$'dir, dolayısıyla $(4, 2, 1)' = (3, 2, 1, 1)$ olur.
:::

::: answer chk:symr-young-modules
1. Şekli $(3, 2)$ olan bir tabloidi ikinci satırı belirler, dolayısıyla $\dim M^{(3, 2)} = \binom{5}{2} = 10$ olur. Tabloit, ikinci satırı $\{1, 2\}$ ya da $\{3, 4, 5\}$'ten bir ikili olduğunda $(1\ 2)$ altında sabit kalır. Demek ki $\xi^{(3, 2)}((1\ 2)) = 1 + 3 = 4$ olur.
2. Burada $\xi^{(n - 1, 1)} = \pi$, $S_n$'nin $n$ nokta üzerindeki permütasyon karakteridir. $n \ge 2$ için $S_n$, farklı noktalardan oluşan herhangi bir ikiliyi böyle başka herhangi bir ikiliye götürür, dolayısıyla etki iki kat geçişlidir. @thm:indr-doubly-transitive gereğince $\chi = \pi - 1$ indirgenemezdir.
3. $\sigma$'nın sabit bıraktığı bir tabloitte $\sigma$'nın her devri tek bir satırın içindedir. $\lambda_1$'den uzun bir devir hiçbir satıra sığmaz, dolayısıyla hiçbir tabloit sabit kalmaz.
:::

::: answer chk:symr-dominance
1. $(4, 1, 1)$'in sütunlarının uzunlukları $3, 1, 1, 1$'dir, dolayısıyla $(4, 1, 1)' = (3, 1, 1, 1)$ olur. $(3, 3)$'ün kısmi toplamları $3, 6$, $(3, 1, 1, 1)$'inkiler $3, 4, 5, 6$'dır. Demek ki $(3, 3) \trianglerighteq (4, 1, 1)'$ olur. @prop:symr-dominance-transpose gereğince bu, $(4, 1, 1) \trianglerighteq (3, 3)' = (2, 2, 2)$ ile aynıdır; kısmi toplamlar sırasıyla $4, 5, 6$ ve $2, 4, 6$'dır.
2. Böyle doldurmalar yoktur. $t$'nin birinci satırında $3$ sayı vardır ve bunlar $s$'nin $3$ farklı sütununda bulunmalıdır. Ama $s$'nin yalnızca $2$ sütunu vardır. Bu, @lem:symr-row-column lemmasının 1. maddesiyle uyuşur, çünkü $(2, 2) \not\trianglerighteq (3, 1)$'dir.
3. $\lambda \ne (n)$ olsun. O zaman $\lambda_1 \le n - 1$'dir ve her $i$ için $\lambda_1 + \dots + \lambda_i \le n$'dir. $(n - 1, 1)$'in kısmi toplamları önce $n - 1$, sonra $n$'dir. Demek ki $(n - 1, 1)$'in her kısmi toplamı en az $\lambda$'nın kısmi toplamı kadardır.
:::

::: answer chk:symr-characters
1. Burada $(2, 1, 1) = (3, 1)'$'dür, dolayısıyla @thm:symr-unique-common teoreminin 3. maddesi $\langle \xi^{(3, 1)}, \varepsilon\xi^{(2, 1, 1)} \rangle = 1$ verir. Sonra $(3, 1) = (2, 1, 1)'$ ve $(2, 1, 1) \not\trianglerighteq (2, 2)$'dir, dolayısıyla 2. madde $\langle \xi^{(2, 2)}, \varepsilon\xi^{(3, 1)} \rangle = 0$ verir.
2. @prop:symr-conjugate gereğince $\chi^\lambda$ ancak ve ancak $\chi^\lambda = \varepsilon\chi^\lambda = \chi^{\lambda'}$, yani $\lambda = \lambda'$ ise bütün tek permütasyonlarda sıfırdır. $5$'in kendine eşlenik tek bölüntüsü $(3, 1, 1)$'dir.
3. $(n - 1, 1)$'in sütunlarının uzunlukları $2, 1, \dots, 1$'dir, dolayısıyla $(n - 1, 1)' = (2, 1^{n - 2})$ olur. @prop:symr-conjugate gereğince $\chi^{(2, 1^{n - 2})} = \varepsilon\chi^{(n - 1, 1)} = \varepsilon(\pi - 1)$'dir.
:::

::: answer chk:symr-tables
1. Bunlar, satırları $(2, 0, 0), (0, 1, 1)$ olan, satırları $(1, 1, 0), (1, 0, 1)$ olan, satırları $(1, 0, 1), (1, 1, 0)$ olan ve satırları $(0, 1, 1), (2, 0, 0)$ olan matrislerdir. Demek ki bunlardan $4$ tane vardır ve @prop:symr-gram gereğince $\langle \xi^{(2, 2)}, \xi^{(2, 1, 1)} \rangle = 4$'tür.
2. Yalnızca $1$, $(1\ 2)$ ve $(1\ 2\ 3)$ sınıfları sıfırdan farklı terimler verir, dolayısıyla $\langle \xi^{(3, 1, 1)}, \chi^{(4, 1)} \rangle = \frac{1}{120}(20 \cdot 4 + 10 \cdot 6 \cdot 2 + 20 \cdot 2 \cdot 1) = \frac{240}{120} = 2$ olur.
3. $(2, 2, 1) = (3, 2)'$ olduğundan @prop:symr-conjugate $\chi^{(2, 2, 1)}((1\ 2)) = -\chi^{(3, 2)}((1\ 2)) = -1$ verir.
:::

::: answer chk:symr-lattice
1. $(3, 2, 1)$'in köşeleri $f^{(3, 2, 1)} = f^{(3, 2)} + f^{(3, 1, 1)} + f^{(2, 2, 1)} = 5 + 6 + 5 = 16$ verir.
2. Çizgiden önce birinci satır yazılmak üzere doldurmalar $1\,2\,3 \mid 4\,5$, $1\,2\,4 \mid 3\,5$, $1\,2\,5 \mid 3\,4$, $1\,3\,4 \mid 2\,5$ ve $1\,3\,5 \mid 2\,4$'tür.
3. Karesi $1$ olan bir permütasyon, ayrık transpozisyonların bir çarpımıdır. Transpozisyonsuz $1$ tane, bir transpozisyonlu $\binom{5}{2} = 10$ tane ve iki transpozisyonlu $15$ tane vardır, çünkü sabit nokta için $5$ seçim ve öteki dört noktayı ikililere ayırmak için $3$ yol vardır. Demek ki $26$ tane vardır.
:::

::: answer chk:symr-alternating
1. $8$'in, parçaları birbirinden farklı tek sayılar olan bölüntüleri $(7, 1)$ ve $(5, 3)$'tür. Uzunluğu $7$ olan kancanın kolu $3$, bacağı $3$'tür ve uzunluğu $1$ olan sonraki kanca tek bir kutudur. Demek ki $(7, 1)$, $(4, 2, 1, 1)$'i verir. Aynı şekilde $(5, 3)$, $(3, 3, 2)$'yi verir. İkisi de kendine eşleniktir.
2. $7$'nin, parçaları birbirinden farklı tek sayılar olan bölüntüsü yalnızca $(7)$'dir, dolayısıyla $(4, 1, 1, 1)$, $7$'nin kendine eşlenik tek bölüntüsüdür. $7$'nin öteki $14$ bölüntüsü $7$ çift oluşturur. Demek ki $A_7$'nin $7 + 2 = 9$ indirgenemez karakteri vardır.
3. $(3, 2, 1)$ bölüntüsü kendine eşleniktir, dolayısıyla @prop:symr-conjugate gereğince $\chi^{(3, 2, 1)} = \varepsilon\chi^{(3, 2, 1)}$'dir. $(1\ 2)$'de bu, $\chi^{(3, 2, 1)}((1\ 2)) = -\chi^{(3, 2, 1)}((1\ 2))$ der, dolayısıyla değer $0$'dır.
:::

## Alıştırmalar

::: solution exr:symr-five-classes
$5$'in bölüntüleri ve $120/z_\lambda$ sınıf büyüklükleri şöyledir: $(5)$ için $120/5 = 24$; $(4, 1)$ için $120/4 = 30$; $(3, 2)$ için $120/6 = 20$; $(3, 1, 1)$ için $120/6 = 20$; $(2, 2, 1)$ için $120/8 = 15$; $(2, 1, 1, 1)$ için $120/12 = 10$; $(1^5)$ için $120/120 = 1$. Büyüklüklerin toplamı $120$'dir. Uzunluğu $k$ olan bir devrin işareti $(-1)^{k - 1}$'dir, dolayısıyla uzunluğu çift sayı olan devirlerinin sayısı çift sayı olan bir permütasyon çifttir. $A_5$'teki sınıflar $(5)$, $(3, 1, 1)$, $(2, 2, 1)$ ve $(1^5)$'tir ve bunlarda $24 + 20 + 15 + 1 = 60$ eleman vardır.
:::

::: solution exr:symr-z-221
Burada $m_2 = 2$ ve $m_1 = 1$'dir, dolayısıyla $z_{(2, 2, 1)} = 2^2 \cdot 2! \cdot 1 = 8$ olur. Bir permütasyon ancak ve ancak $\sigma = (1\ 2)(3\ 4)$'ün her devrini $\sigma$'nın aynı uzunluktaki bir devrine götürüyorsa $\sigma$ ile değişmelidir. Demek ki $5$'i sabit bırakır ve $\{1, 2\}$ ile $\{3, 4\}$ kümelerini permüte eder. Merkezleyen
$$ \{1, (1\ 2), (3\ 4), (1\ 2)(3\ 4), (1\ 3)(2\ 4), (1\ 4)(2\ 3), (1\ 3\ 2\ 4), (1\ 4\ 2\ 3)\}, $$
kümesidir ve $8$ elemanı vardır. $\sigma$'nın sınıfında $120/8 = 15$ eleman vardır.
:::

::: solution exr:symr-dim-m32
Şekli $(3, 2)$ olan bir tabloidi ikinci satırı, yani $5$ sayının $2$'sinden oluşan bir küme belirler. Demek ki $\dim M^{(3, 2)} = \binom{5}{2} = 10$ olur. Bir tabloidi $\sigma$ ancak ve ancak ikinci satırı $\sigma$'nın devirlerinin bir birleşimi ise sabit bırakır. Toplam uzunluğu $2$ olan bu birleşimleri $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $(1\ 2\ 3)(4\ 5)$, $(1\ 2\ 3\ 4)$, $(1\ 2\ 3\ 4\ 5)$ sırasıyla sayın.

- $1$ için $10$ ikilinin hepsi.
- $(1\ 2)$ için $\{1, 2\}$ ikilisi ve $\{3, 4, 5\}$'ten $3$ ikili, yani $4$.
- $(1\ 2)(3\ 4)$ için $\{1, 2\}$ ve $\{3, 4\}$ ikilileri, yani $2$.
- $(1\ 2\ 3)$ için ve $(1\ 2\ 3)(4\ 5)$ için $\{4, 5\}$ ikilisi, yani $1$.
- $(1\ 2\ 3\ 4)$ ve $(1\ 2\ 3\ 4\ 5)$ için hiçbir ikili yoktur.

Demek ki @sec:symr-tables kısmındaki gibi $\xi^{(3, 2)} = 10, 4, 2, 1, 1, 0, 0$ olur.
:::

::: solution exr:symr-incomparable
Azalan sözlük sırasında $5$'in bölüntüleri $(5)$, $(4, 1)$, $(3, 2)$, $(3, 1, 1)$, $(2, 2, 1)$, $(2, 1, 1, 1)$ ve $(1^5)$'tir. Her biri bir sonrakine baskındır: kısmi toplamları karşılaştırın, örneğin $3, 4, 5$'e karşı $3, 5$ ve $2, 4, 5$'e karşı $3, 4, 5$. Baskınlık geçişkendir, dolayısıyla bu liste bir zincirdir ve $5$'in herhangi iki bölüntüsü karşılaştırılabilir.

$6$ için her ikilinin kısmi toplamlarını karşılaştırın. Karşılaştırılamayan iki ikili vardır. Birincisi, kısmi toplamları $4, 5, 6$ ve $3, 6$ olan $(4, 1, 1)$ ve $(3, 3)$'tür. İkincisi, kısmi toplamları $3, 4, 5, 6$ ve $2, 4, 6$ olan $(3, 1, 1, 1)$ ve $(2, 2, 2)$'dir. Bunlar, @prop:symr-dominance-transpose önermesinin öngördüğü gibi, birinci ikilinin eşlenikleridir. Öteki bütün ikililer karşılaştırılabilir.
:::

::: solution exr:symr-centralizer-count
Parantezlerin bir doldurması tipi $\lambda$ olan bir permütasyon verir ve tipi $\lambda$ olan her permütasyon en az bir doldurmadan gelir. İki doldurma, biri ötekinden şu değişikliklerle elde edildiğinde aynı permütasyonu verir:

- uzunluğu $i$ olan bir parantezin içindeki sayıların döndürülmesi; her parantez için $i$ seçim vardır;
- uzunluğu $i$ olan $m_i$ parantezin kendi aralarında bir permütasyonu; $m_i!$ seçim vardır.

Bu değişiklikler doldurmalar üzerinde serbestçe etki eder ve bir permütasyonun bütün doldurmalarını verir, çünkü bir permütasyon devirlerinin kümesini belirler ve her devrin tam olarak $i$ yazılışı vardır. Demek ki tipi $\lambda$ olan her permütasyon tam olarak $\prod_i i^{m_i}m_i! = z_\lambda$ doldurmadan gelir. $n!$ doldurma vardır, dolayısıyla sınıfta $n!/z_\lambda$ eleman vardır ve yörünge-sabitleyen teoremi gereğince merkezleyenin mertebesi $z_\lambda$'dır.
:::

::: solution exr:symr-transpose-min
$\lambda'_1 + \dots + \lambda'_j$ sayısı $\lambda$'nın ilk $j$ sütunundaki kutuları sayar. $i$ satırında bunlardan $\min(\lambda_i, j)$ tane vardır, dolayısıyla
$$ \lambda'_1 + \dots + \lambda'_j = \sum_i \min(\lambda_i, j). $$
Her $r \ge 0$ için, $i \le r$ olduğunda $\min(\lambda_i, j) \le j$, $i > r$ olduğunda $\min(\lambda_i, j) \le \lambda_i$'dir. Demek ki toplam en çok $rj + \sum_{i > r}\lambda_i$'dir. $r$, $\lambda_i \ge j$ olan parçaların sayısı olduğunda eşitlik geçerlidir. Bu, formülü ispatlar.

Şimdi $\mu \trianglerighteq \lambda$ olsun. O zaman her $r$ için $\sum_{i > r}\mu_i = n - (\mu_1 + \dots + \mu_r) \le n - (\lambda_1 + \dots + \lambda_r) = \sum_{i > r}\lambda_i$ olur. Demek ki $rj + \sum_{i > r}\mu_i \le rj + \sum_{i > r}\lambda_i$'dir ve $r$ üzerinden minimumlar $\mu'_1 + \dots + \mu'_j \le \lambda'_1 + \dots + \lambda'_j$ eşitsizliğini sağlar. Bu her $j$ için geçerlidir, dolayısıyla $\lambda' \trianglerighteq \mu'$ olur. Karşıtı, $\lambda'' = \lambda$ olduğundan, bu yönün $\lambda'$ ve $\mu'$'ye uygulanmasından çıkar.
:::

::: solution exr:symr-hook-character
$(n - 1, 1)$'in sütunlarının uzunlukları $2, 1, \dots, 1$'dir, dolayısıyla $(2, 1^{n - 2}) = (n - 1, 1)'$ olur. @prop:symr-conjugate gereğince $\chi^{(2, 1^{n - 2})} = \varepsilon\chi^{(n - 1, 1)} = \varepsilon(\pi - 1)$'dir.

Bir transpozisyon $n - 2$ noktayı sabit bırakır ve işareti $-1$'dir, dolayısıyla değer $-(n - 3) = 3 - n$'dir. Bir $n$-devir hiçbir noktayı sabit bırakmaz ve işareti $(-1)^{n - 1}$'dir, dolayısıyla değer $(-1)^{n - 1}(0 - 1) = (-1)^n$'dir. $n = 5$ için bunlar, @fig:symr-s5-table içindeki $\chi^{(2, 1^3)}$ satırındaki gibi, $-2$ ve $-1$'dir.
:::

::: solution exr:symr-rational-powers
$c$, $\sigma$'nın uzunluğu $l$ olan bir devri olsun. O zaman $l$, $m$'yi böler, dolayısıyla $k$, $l$ ile aralarında asaldır ve $c^k$ yine aynı noktalar üzerinde uzunluğu $l$ olan bir devirdir. Demek ki $\sigma^k$'nin devir tipi $\sigma$'nınkiyle aynıdır ve A3, @thm:alt-conjugacy gereğince $\sigma^k$, $\sigma$ ile eşleniktir.

$\chi$, bir $\rho$ temsilinin karakteri olsun. $\rho(\sigma)^m = I$ olduğundan $\rho(\sigma)$ matrisi köşegenleştirilebilirdir ve $\eta_1, \dots, \eta_d$ özdeğerleri $m$. birim kökleridir. O zaman $\chi(\sigma^k) = \sum_i \eta_i^k$'dir ve $m$ ile aralarında asal olan $k$ için $\chi(\sigma^k) = \chi(\sigma)$ olur. $\varphi(m)$, $m$ ile aralarında asal olan $k \in \{0, \dots, m - 1\}$'lerin sayısı olsun. Demek ki
$$ \varphi(m)\chi(\sigma) = \sum_{i = 1}^{d} \; \sum_{\gcd(k, m) = 1} \eta_i^k . $$
Her $\eta$ $m$. birim kökü için $S(\eta) = \sum_{\gcd(k, m) = 1}\eta^k$'nin bir tam sayı olduğunu göstermek yeter. $m$'nin bir $e$ böleni için $A(e) = \sum_{0 \le k < m,\ e \mid k}\eta^k$ olsun. Bu, $\eta^e$'nin $m/e$ terimli bir geometrik toplamıdır, dolayısıyla $\eta^e = 1$ ise $A(e) = m/e$, değilse $A(e) = 0$'dır. $p_1, \dots, p_r$, $m$'yi bölen asallar olsun. Bu asallar üzerinden içerme ve dışlama ile
$$ S(\eta) = \sum_{I \subseteq \{1, \dots, r\}} (-1)^{|I|}A\Bigl(\prod_{i \in I}p_i\Bigr), $$
olur ve bu bir tam sayıdır. Demek ki $\chi(\sigma)$, bir tam sayının $\varphi(m)$'ye bölümüdür ve rasyoneldir. @prop:bpq-character-values gereğince $\chi(\sigma)$ aynı zamanda bir cebirsel tam sayıdır, dolayısıyla @prop:bpq-rational, @cor:symr-rational sonucunun tam sayı değerlerini yeniden verir.
:::

::: solution exr:symr-sum-z
Tipi $\lambda$ olan sınıfta $n!/z_\lambda$ eleman vardır ve sınıflar $S_n$'yi doldurur. Demek ki $\sum_\lambda n!/z_\lambda = n!$ olur ve bu, birinci toplamı verir. İkincisi için $\sum_\lambda \varepsilon(\lambda)\,n!/z_\lambda = \sum_{\sigma \in S_n}\varepsilon(\sigma)$'dır. $n \ge 2$ için $(1\ 2)$ ile çarpma, çift permütasyonlardan tek permütasyonlara birebir örten bir dönüşümdür, dolayısıyla toplam $0$'dır. Karakterlerin dilinde iki toplam $\langle 1, 1 \rangle = 1$ ve $\langle \varepsilon, 1 \rangle = 0$'dır.
:::

::: solution exr:symr-s4-matrices
Bölüntüleri $(4), (3, 1), (2, 2), (2, 1, 1), (1^4)$ olarak sıralayın. Matrisleri saymak, $\langle \xi^\lambda, \xi^\mu \rangle$'lerin, satırları şunlar olan simetrik tablosunu verir:
$$ (1, 1, 1, 1, 1), \quad (1, 2, 2, 3, 4), \quad (1, 2, 3, 4, 6), \quad (1, 3, 4, 7, 12), \quad (1, 4, 6, 12, 24) . $$
Örneğin satır toplamları $(3, 1)$ ve sütun toplamları $(2, 1, 1)$ olan matrislerin ikinci satırı $(1, 0, 0)$, $(0, 1, 0)$ ya da $(0, 0, 1)$'dir, dolayısıyla bunlardan $3$ tane vardır. Son satır $\xi^\mu(1) = 24/|S_\mu|$'dür.

$m_{\lambda\lambda} = 1$ ve $\mu \trianglerighteq \lambda$ olmadıkça $m_{\lambda\mu} = 0$ olmak üzere $\xi^\lambda = \sum_\mu m_{\lambda\mu}\chi^\mu$ yazın (@prop:symr-triangular). O zaman $\langle \xi^\lambda, \xi^\mu \rangle = \sum_\nu m_{\lambda\nu}m_{\mu\nu}$ olur ve $m$'nin satırları birer birer çıkar.

- $\xi^{(4)} = \chi^{(4)}$.
- $\langle \xi^{(3, 1)}, \xi^{(4)} \rangle = 1$ ve norm $2$'dir, dolayısıyla $\xi^{(3, 1)} = \chi^{(4)} + \chi^{(3, 1)}$ olur.
- $\xi^{(2, 2)}$'nin şimdiye kadarki iki satırla iç çarpımları $1$ ve $2$'dir, dolayısıyla $\chi^{(4)}$ ve $\chi^{(3, 1)}$'deki katsayıları $1$ ve $1$'dir. $3 = 1 + 1 + 1$ normu, $\chi^{(2, 2)}$'yi bir kez bırakır.
- $\xi^{(2, 1, 1)}$ için $1, 3, 4$ iç çarpımları $1, 2, 1$ katsayılarını verir ve $7 = 1 + 4 + 1 + 1$ normu, $\chi^{(2, 1, 1)}$'i bir kez bırakır.
- $\xi^{(1^4)}$ için $1, 4, 6, 12$ iç çarpımları $1, 3, 2, 3$ katsayılarını verir ve $24 = 1 + 9 + 4 + 9 + 1$ normu, $\chi^{(1^4)}$'ü bir kez bırakır.

Demek ki $\xi^{(2, 1, 1)} = \chi^{(4)} + 2\chi^{(3, 1)} + \chi^{(2, 2)} + \chi^{(2, 1, 1)}$ ve $\xi^{(1^4)} = \chi^{(4)} + 3\chi^{(3, 1)} + 2\chi^{(2, 2)} + 3\chi^{(2, 1, 1)} + \chi^{(1^4)}$ olur. Sonuncusu düzenli karakterdir; her $\chi^\mu$ derecesi kadar geçer.
:::

::: solution exr:symr-lean-inverse
```lean
import Mathlib.GroupTheory.Perm.Cycle.Type

example {n : ℕ} (σ : Equiv.Perm (Fin n)) : IsConj σ σ⁻¹ :=
  Equiv.Perm.isConj_iff_cycleType_eq.mpr (Equiv.Perm.cycleType_inv σ).symm
```
`Equiv.Perm.cycleType_inv` lemması `σ⁻¹.cycleType = σ.cycleType` olduğunu söyler, çünkü bir devrin tersi aynı noktalar üzerinde bir devirdir. Sonra `isConj_iff_cycleType_eq`, eşit devir tiplerini bir eşlenikliğe dönüştürür. $S_n$'nin bir $\chi$ karakteri için $\chi(\sigma^{-1}) = \overline{\chi(\sigma)}$'dır; $\sigma^{-1}$, $\sigma$ ile eşlenik olduğundan da $\chi(\sigma^{-1}) = \chi(\sigma)$'dır. Demek ki $\chi(\sigma)$ gerçektir.
:::

::: solution exr:symr-s6-table
`examples/A8/symmetric/symmetric_test.go` içindeki `TestS6` testi `Table(6)`'yı çağırır, dereceleri ve $(3, 2, 1)$'in $6$'nın kendine eşlenik tek bölüntüsü olduğunu kontrol eder. `TestTables`'ın $\chi^{\lambda'} = \varepsilon\chi^\lambda$ kontrolüyle birlikte bu, tek permütasyonlarda sıfır olan satırları verir. `TestTables` satırların ortonormal olduğunu kontrol eder. $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2)(3\ 4)(5\ 6)$, $(1\ 2\ 3)$, $(1\ 2\ 3)(4\ 5)$, $(1\ 2\ 3)(4\ 5\ 6)$, $(1\ 2\ 3\ 4)$, $(1\ 2\ 3\ 4)(5\ 6)$, $(1\ 2\ 3\ 4\ 5)$ ve $(1\ 2\ 3\ 4\ 5\ 6)$ sınıflarını alın. Tablo şöyledir.

| | $1$ | $2$ | $2^2$ | $2^3$ | $3$ | $3\,2$ | $3^2$ | $4$ | $4\,2$ | $5$ | $6$ |
|---|---|---|---|---|---|---|---|---|---|---|---|
| büyüklük | $1$ | $15$ | $45$ | $15$ | $40$ | $120$ | $40$ | $90$ | $90$ | $144$ | $120$ |
| $(6)$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ | $1$ |
| $(5, 1)$ | $5$ | $3$ | $1$ | $-1$ | $2$ | $0$ | $-1$ | $1$ | $-1$ | $0$ | $-1$ |
| $(4, 2)$ | $9$ | $3$ | $1$ | $3$ | $0$ | $0$ | $0$ | $-1$ | $1$ | $-1$ | $0$ |
| $(4, 1, 1)$ | $10$ | $2$ | $-2$ | $-2$ | $1$ | $-1$ | $1$ | $0$ | $0$ | $0$ | $1$ |
| $(3, 3)$ | $5$ | $1$ | $1$ | $-3$ | $-1$ | $1$ | $2$ | $-1$ | $-1$ | $0$ | $0$ |
| $(3, 2, 1)$ | $16$ | $0$ | $0$ | $0$ | $-2$ | $0$ | $-2$ | $0$ | $0$ | $1$ | $0$ |
| $(3, 1^3)$ | $10$ | $-2$ | $-2$ | $2$ | $1$ | $1$ | $1$ | $0$ | $0$ | $0$ | $-1$ |
| $(2, 2, 2)$ | $5$ | $-1$ | $1$ | $3$ | $-1$ | $-1$ | $2$ | $1$ | $-1$ | $0$ | $0$ |
| $(2, 2, 1, 1)$ | $9$ | $-3$ | $1$ | $-3$ | $0$ | $0$ | $0$ | $1$ | $1$ | $-1$ | $0$ |
| $(2, 1^4)$ | $5$ | $-3$ | $1$ | $1$ | $2$ | $0$ | $-1$ | $-1$ | $-1$ | $0$ | $1$ |
| $(1^6)$ | $1$ | $-1$ | $1$ | $-1$ | $1$ | $-1$ | $1$ | $-1$ | $1$ | $1$ | $-1$ |

Tek permütasyonların sınıfları $2$, $2^3$, $3\,2$, $4$ ve $6$ sütunlarıdır. Bunların hepsinde $0$ olan yalnızca $(3, 2, 1)$ satırıdır ve $(3, 2, 1)$, $6$'nın kendine eşlenik tek bölüntüsüdür. Derecelerin karelerinin toplamı $1 + 25 + 81 + 100 + 25 + 256 + 100 + 25 + 81 + 25 + 1 = 720$'dir.
:::

::: solution exr:symr-row-column-sort
Bir sayı $t$'nin $j$ satırında ise düzeyi $j$'dir diyelim. Varsayım gereğince $s$'nin her sütununda her düzeyden en çok bir sayı vardır. $s$'yi her sütunun içinde, $i = 1, 2, \dots$ için adım adım değiştirin. $i$ adımında, her sütunda düzeyi $i$ olan sayıyı, varsa, düzeyi $1, \dots, i - 1$ olan sayıların altındaki en yüksek yere taşıyın. Bu, her sütundaki sayılar kümesini korur, dolayısıyla varsayım geçerli kalır.

$i$ adımından sonra sütunda düzeyi $1, \dots, i$ olan sayılar en üstteki yerlerdedir ve bunlar en çok $i$ tanedir. Demek ki yeni doldurmanın ilk $i$ satırındadırlar. $t$'nin ilk $i$ satırının $\lambda_1 + \dots + \lambda_i$ sayısının hepsi artık $\mu$'nün bir doldurmasının ilk $i$ satırındadır ve bu satırlarda $\mu_1 + \dots + \mu_i$ yer vardır. Demek ki her $i$ için $\mu_1 + \dots + \mu_i \ge \lambda_1 + \dots + \lambda_i$, yani $\mu \trianglerighteq \lambda$ olur.
:::

::: solution exr:symr-unique-orbits
$\varepsilon\operatorname{Ind}_{S_{\lambda'}}1 = \operatorname{Ind}_{S_{\lambda'}}\operatorname{Res}\varepsilon$ olduğundan karşılıklılık $\langle \xi^\lambda, \varepsilon\xi^{\lambda'} \rangle = \langle \operatorname{Res}_{S_{\lambda'}}\xi^\lambda, \varepsilon \rangle$ verir. $\operatorname{Res}_{S_{\lambda'}}\xi^\lambda$ karakteri, $S_{\lambda'}$'nın şekli $\lambda$ olan tabloitler üzerindeki permütasyon karakteridir. Bu, $K$ yörüngedeki bir tabloidin sabitleyeni olmak üzere, yörüngeler üzerinden $\operatorname{Ind}_K^{S_{\lambda'}}1$'lerin toplamıdır. Karşılıklılık gereğince $\langle \operatorname{Ind}_K 1, \varepsilon \rangle = \langle 1, \operatorname{Res}_K\varepsilon \rangle_K$'dir; bu, $\varepsilon$, $K$ üzerinde aşikâr ise $1$, değilse $0$'dır.

$\lambda$'nın bir $s$ doldurmasını alın ve $S_{\lambda'}$, $s$'nin her sütununu kendi üzerine götüren permütasyonların grubu olsun. Sütun uzunlukları $\lambda'_1, \lambda'_2, \dots$'dür, dolayısıyla bu grup $S_{\lambda'}$ Young alt grubuyla eşleniktir ve hangisinden indüklenirse indüklensin aynı karakter elde edilir. Bir $\{t\}$ tabloidinin bu gruptaki sabitleyeni, her ($t$'nin $i$ satırı) $\cap$ ($s$'nin $j$ sütunu) kümesini kendi üzerine götüren permütasyonların grubudur. Bu kümelerden birinde iki sayı varsa $K$ bunların transpozisyonunu içerir ve $\varepsilon$, $K$ üzerinde aşikâr değildir. Yoksa $K = 1$'dir. Demek ki iç çarpım, $t$'nin bir satırındaki sayıların hiçbir ikisi $s$'nin aynı sütununda bulunmayan $\{t\}$ tabloitlerinin yörüngelerinin sayısıdır.

@lem:symr-row-column lemmasının 2. maddesi gereğince böyle bir $t$'nin $i$ satırında, $s$'nin $1, \dots, \lambda_i$ sütunlarının her birinden bir sayı vardır. Demek ki $\{t\}$, her $j$ sütunu için, $j$ sütununun sayıları ile $\lambda_i \ge j$ olan $i$ satırları arasında birebir örten bir eşleme verir. Sütun grubu bu eşlemeler üzerinde serbestçe ve tek bir yörüngeyle etki eder. Bu yörüngenin bir elemanı $s$'nin kendi tabloididir. Demek ki tam olarak bir yörünge vardır ve $\langle \xi^\lambda, \varepsilon\xi^{\lambda'} \rangle = 1$ olur.
:::

::: solution exr:symr-split-direct
$\chi = \chi^\lambda$ olsun. $\frac{1}{2}(1 + \varepsilon)$ fonksiyonu $A_n$ üzerinde $1$, dışında $0$'dır, dolayısıyla
$$ \langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_{A_n} = \frac{2}{n!}\sum_{\sigma \in S_n}\frac{1 + \varepsilon(\sigma)}{2}|\chi(\sigma)|^2 = \langle \chi, \chi \rangle + \langle \chi, \varepsilon\chi \rangle = 1 + \langle \chi, \varepsilon\chi \rangle . $$
Burada $\varepsilon\chi = \chi^{\lambda'}$, @prop:symr-conjugate gereğince indirgenemezdir. $\lambda' \ne \lambda$ ise $\langle \chi, \varepsilon\chi \rangle = 0$'dır, dolayısıyla $\operatorname{Res}\chi$'nin normu $1$'dir ve $\operatorname{Res}\chi$ indirgenemezdir. $A_n$ üzerinde $\varepsilon = 1$ olduğundan $\operatorname{Res}\chi^{\lambda'}$'ya eşittir. Bu, 1. maddedir.

$\lambda' = \lambda$ ise $\operatorname{Res}\chi$'nin normu $2$'dir, dolayısıyla $A_n$'nin farklı $\theta_1, \theta_2$ indirgenemez karakterleriyle $\operatorname{Res}\chi = \theta_1 + \theta_2$ olur. $\tau = (1\ 2)$ ve ${}^\tau\theta(a) = \theta(\tau^{-1}a\tau)$ olsun. $a \in A_n$ için indüklenmiş karakterin formülü $(\operatorname{Ind}\theta_1)(a) = \theta_1(a) + {}^\tau\theta_1(a)$ verir ve $A_n$ dışında $\operatorname{Ind}\theta_1 = 0$'dır. Karşılıklılık gereğince $\langle \operatorname{Ind}\theta_1, \chi \rangle = \langle \theta_1, \operatorname{Res}\chi \rangle = 1$ olur. Demek ki $\psi$ bir karakter ya da $\psi = 0$ olmak üzere $\operatorname{Ind}\theta_1 = \chi + \psi$'dir.

$\chi$ karakteri $S_n$ üzerinde bir sınıf fonksiyonudur, dolayısıyla ${}^\tau\theta_1 + {}^\tau\theta_2 = \operatorname{Res}\chi = \theta_1 + \theta_2$ olur ve ${}^\tau\theta_1$, $\theta_1$ ya da $\theta_2$'dir. ${}^\tau\theta_1 = \theta_1$ olduğunu varsayın. O zaman ${}^\tau\theta_2 = \theta_2$'dir ve $\operatorname{Ind}\theta_1$'in kısıtlaması $2\theta_1$'dir. Ama bu kısıtlama $\operatorname{Res}\chi = \theta_1 + \theta_2$'yi de içerir; bu olanaksızdır. Demek ki ${}^\tau\theta_1 = \theta_2$ olur. O zaman $\theta_1(1) = \theta_2(1) = \chi(1)/2$'dir ve $\theta_1$ ile $\theta_2$, $S_n$ altında eşleniktir. Bu, 2. maddedir.
:::

::: solution exr:symr-s5-gram-schmidt
@sec:symr-tables kısmının sınıf sırasını kullanın. Devirleri satırlara koyma yollarını saymak şunları verir:
$$ \xi^{(2, 2, 1)} = 30, 6, 2, 0, 0, 0, 0, \qquad \xi^{(2, 1^3)} = 60, 6, 0, 0, 0, 0, 0, \qquad \xi^{(1^5)} = 120, 0, 0, 0, 0, 0, 0 . $$
$1, 10, 15, 20, 20, 30, 24$ sınıf büyüklükleriyle, $\xi^{(2, 2, 1)}$'in $\chi^{(5)}, \chi^{(4, 1)}, \chi^{(3, 2)}, \chi^{(3, 1, 1)}$ ile iç çarpımları $1, 2, 2, 1$'dir. Örneğin $\langle \xi^{(2, 2, 1)}, \chi^{(4, 1)} \rangle = \frac{1}{120}(30 \cdot 4 + 10 \cdot 6 \cdot 2) = 2$'dir. Demek ki
$$ \chi^{(2, 2, 1)} = \xi^{(2, 2, 1)} - 1 - 2\chi^{(4, 1)} - 2\chi^{(3, 2)} - \chi^{(3, 1, 1)} = 5, -1, 1, -1, -1, 1, 0 . $$
Sonra $\langle \xi^{(2, 1^3)}, \chi \rangle = \frac{1}{2}(\chi(1) + \chi((1\ 2)))$'dir; bu, şimdiye kadarki beş satır için $1, 3, 3, 3, 2$ verir. Demek ki
$$ \chi^{(2, 1^3)} = \xi^{(2, 1^3)} - 1 - 3\chi^{(4, 1)} - 3\chi^{(3, 2)} - 3\chi^{(3, 1, 1)} - 2\chi^{(2, 2, 1)} = 4, -2, 0, 1, 1, 0, -1 . $$
Son olarak $\langle \xi^{(1^5)}, \chi \rangle = \chi(1)$'dir; bu, $1, 4, 5, 6, 5, 4$ verir ve
$$ \chi^{(1^5)} = \xi^{(1^5)} - \sum_{\mu \ne (1^5)}\chi^\mu(1)\chi^\mu = 1, -1, 1, 1, -1, -1, 1 . $$
$\varepsilon$ işareti $1, -1, 1, 1, -1, -1, 1$'dir. Demek ki, $(2, 2, 1) = (3, 2)'$, $(2, 1^3) = (4, 1)'$ ve $(1^5) = (5)'$ olduğundan, üç satır @prop:symr-conjugate önermesinin söylediği gibi $\varepsilon\chi^{(3, 2)}$, $\varepsilon\chi^{(4, 1)}$ ve $\varepsilon$'dur.
:::

::: solution exr:symr-frobenius-formula
1. $\alpha_i \ge 0$ olsun. Satır büyüklükleri $\alpha_1, \dots, \alpha_k$ olan tabloitler, $M^\mu$'ye izomorf bir permütasyon modülünün tabanını oluşturur: satırları büyüklüklerinin sırasına göre yeniden numaralayın. Böyle bir tabloidi $\sigma$ ancak ve ancak $\sigma$'nın her devri tek bir satırın içindeyse sabit bırakır. Demek ki $\xi^\alpha(\sigma)$, her devri bir $i$ satırına, $i$ satırındaki uzunlukların toplamı $\alpha_i$ olacak biçimde koyma yollarının sayısıdır. $\prod_j (x_1^{\rho_j} + \dots + x_k^{\rho_j})$ çarpımı açıldığında, $j$ çarpanında $x_i^{\rho_j}$ teriminin seçilmesi $j$ devrini $i$ satırına koyar. Demek ki $x_1^{\alpha_1} \cdots x_k^{\alpha_k}$'nin katsayısı aynı yerleştirmeleri sayar. En az bir $\alpha_i < 0$ olduğunda iki taraf da $0$'dır.
2. $w \ne 1$ ve bütün $\alpha_i \ge 0$ olmak üzere $\alpha = \lambda + \delta - w(\delta)$ olsun. Her $r$ için
$$ \alpha_1 + \dots + \alpha_r = \lambda_1 + \dots + \lambda_r + (\delta_1 + \dots + \delta_r) - (\delta_{w(1)} + \dots + \delta_{w(r)}) \ge \lambda_1 + \dots + \lambda_r , $$
olur, çünkü $\delta_1, \dots, \delta_r$, $\delta$'nın en büyük $r$ elemanıdır. Eşitsizlik en az bir $r$ için kesindir, çünkü $w$'nin $\{1, \dots, r\}$'yi her $r$ için kendi üzerine götürdüğü doğru değildir. $\mu$, $\alpha$'nın sıralanmış hâli olsun. Sıralamak ilk $r$ elemanın toplamını yalnızca artırabilir, dolayısıyla $\mu \trianglerighteq \lambda$ ve $\mu \ne \lambda$ olur. Demek ki $b_\mu$ tam sayılarıyla $\omega_\lambda = \xi^\lambda + \sum_{\mu \triangleright \lambda} b_\mu\xi^\mu$ olur. @prop:symr-triangular gereğince $\xi^\lambda$, $\chi^\lambda$ ile $\nu \triangleright \lambda$ olan $\chi^\nu$ karakterlerinin toplamıdır ve $\mu \triangleright \lambda$ olan her $\xi^\mu$, $\nu \trianglerighteq \mu \triangleright \lambda$ olan $\chi^\nu$ karakterlerinin bir toplamıdır. Bu, $\omega_\lambda$'nın biçimini verir.
3. $S_4$ için @prop:symr-triangular önermesinden sonraki ve @exr:symr-s4-matrices alıştırmasındaki ayrışımları kullanın. $\lambda = (4)$ için $\omega = \xi^{(4)} = \chi^{(4)}$'tür. $\delta = (1, 0)$ olan $(3, 1)$ ve $(2, 2)$ için $\omega_{(3, 1)} = \xi^{(3, 1)} - \xi^{(4)} = \chi^{(3, 1)}$ ve $\omega_{(2, 2)} = \xi^{(2, 2)} - \xi^{(3, 1)} = \chi^{(2, 2)}$ olur. $\delta = (2, 1, 0)$ olan $(2, 1, 1)$ için sıfırdan farklı dört terim $\omega = \xi^{(2, 1, 1)} - \xi^{(2, 2)} - \xi^{(3, 1)} + \xi^{(4)} = \chi^{(2, 1, 1)}$ verir. $\delta = (3, 2, 1, 0)$ olan $(1^4)$ için $24$ terimin sekizi sıfırdan farklıdır ve bunlar şunu verir:
$$ \omega_{(1^4)} = \xi^{(1^4)} - 3\xi^{(2, 1, 1)} + \xi^{(2, 2)} + 2\xi^{(3, 1)} - \xi^{(4)} . $$
$\chi^{(4)}$'ün katsayısı $1 - 3 + 1 + 2 - 1 = 0$, $\chi^{(3, 1)}$'inki $3 - 6 + 1 + 2 = 0$, $\chi^{(2, 2)}$'ninki $2 - 3 + 1 = 0$ ve $\chi^{(2, 1, 1)}$'inki $3 - 3 = 0$'dır. Demek ki $\omega_{(1^4)} = \chi^{(1^4)}$ olur.
:::

::: solution exr:symr-column-sums
1. Bir $q$ permütasyonu ancak ve ancak $\sigma q\sigma^{-1}$, $\sigma t$'nin her sütununu kendi üzerine götürüyorsa $t$'nin her sütununu kendi üzerine götürür. $\varepsilon(\sigma q\sigma^{-1}) = \varepsilon(q)$ ve $\sigma\{qt\} = \{(\sigma q\sigma^{-1})\sigma t\}$ olduğundan $\sigma e_t$'nin toplamı $e_{\sigma t}$'nin toplamıdır.
2. Bir tabloidi, aralarında bir çizgi olan iki satırı olarak yazın. $t_1$'in sütunları $\{1, 3\}$ ve $\{2, 4\}$, $t_2$'ninkiler $\{1, 2\}$ ve $\{3, 4\}$'tür. Demek ki
$$ e_1 = e_{t_1} = \{12|34\} - \{14|23\} - \{23|14\} + \{34|12\}, \qquad e_2 = e_{t_2} = \{13|24\} - \{14|23\} - \{23|14\} + \{24|13\} . $$
Bunlar bağımsızdır, çünkü $\{12|34\}$ tabloidi yalnızca $e_1$'de vardır. $q$, $t$'nin her sütununu kendi üzerine götürüyorsa $e_{qt} = \varepsilon(q)e_t$ olur. 1\. madde gereğince $(1\ 2)e_2 = e_{(1\ 2)t_2} = -e_2$'dir ve aynı şekilde $(3\ 4)e_2 = -e_2$'dir. $(1\ 2)t_1$ doldurmasının sütunları $\{2, 3\}$ ve $\{1, 4\}$'tür ve $e_{(1\ 2)t_1} = \{12|34\} - \{13|24\} - \{24|13\} + \{34|12\} = e_1 - e_2$ olur. Aynısı $(3\ 4)t_1$ için de geçerlidir. Son olarak $(2\ 3)t_1 = t_2$ ve $(2\ 3)t_2 = t_1$'dir. Demek ki matrisler şunlardır:
$$ (1\ 2), (3\ 4) \mapsto \begin{pmatrix} 1 & 0 \\ -1 & -1 \end{pmatrix}, \qquad (2\ 3) \mapsto \begin{pmatrix} 0 & 1 \\ 1 & 0 \end{pmatrix} . $$
Bu üç transpozisyon $S_4$'ü üretir, dolayısıyla $e_1$ ile $e_2$'nin gerdiği uzay bir alt modüldür.
3. $A$ ve $B$, $(1\ 2)$ ve $(2\ 3)$'ün matrisleri olsun. $1$'deki ve $(1\ 2)$'deki izler $2$ ve $0$'dır. $(3\ 4)$'ün matrisi de $A$'dır ve $A^2 = I$'dır, dolayısıyla $(1\ 2)(3\ 4)$'ün izi $2$'dir. $AB$ ve $ABA$ çarpımları $(1\ 2)(2\ 3)$ ve $(1\ 2)(2\ 3)(3\ 4)$'ün, yani bir $3$-devrin ve bir $4$-devrin matrisleridir. İzleri $-1$ ve $0$'dır. Demek ki karakter $1$, $(1\ 2)$, $(1\ 2)(3\ 4)$, $(1\ 2\ 3)$, $(1\ 2\ 3\ 4)$ sınıflarında $2, 0, 2, -1, 0$'dır. Bu, $\chi^{(2, 2)}$, yani @sec:ctab-opening kısmının derecesi $2$ olan karakteridir.
:::
