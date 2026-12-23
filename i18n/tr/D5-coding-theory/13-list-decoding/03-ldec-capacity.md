---
title: "Listeyle çözme kapasitesi"
source: content/D5-coding-theory/13-list-decoding/03-ldec-capacity.md
source_hash: "080c3ef1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Johnson sınırı, uzaklığı verilmiş her kod için geçerlidir ve bazı kodlar çok daha iyisini yapar. Oranı $R$ olan bir kodun kısa listelerinin olabileceği en büyük $\rho$ kesri nedir?

::: theorem thm:ldec-capacity (Rastgele kodların listeleri kısadır) {lean="none: rests on thm:chan-ball-entropy"}
$A$'nın $q \ge 2$ harfi olsun, $0 < \rho < \theta$ ve $0 < \varepsilon < 1 - h_q(\rho)$ olsun. $L = \lceil 1/\varepsilon \rceil$ ve $M = \lceil q^{(1 - h_q(\rho) - \varepsilon)n} \rceil$ yazın. $X_1, \dots, X_M \in A^n$ kelimelerini bağımsız olarak, her birini $A^n$'de düzgün dağılımla seçin. En az $1 - 2q^{-\varepsilon n}$ olasılıkla, yarıçapı $\lfloor \rho n \rfloor$ olan her yuvar $X_i$'yi en çok $L$ tane $i$ indisi için içerir. Bu durumda $\{X_1, \dots, X_M\}$, en az $M/L$ kelimesi olan, $(\rho, L)$-listeyle çözülebilir bir koddur.
:::

::: proof
$V = V_q(n, \lfloor \rho n \rfloor)$ olsun. @thm:chan-ball-entropy gereğince ve $h_q$, $[0, \theta]$ üzerinde arttığı için $V \le q^{h_q(\rho) n}$'dir. Birinci iddia geçersizse, bir $y$ merkezi ve $X_i \in B(y, \lfloor \rho n \rfloor)$ olan $L + 1$ tane $i$ indisinin bir kümesi vardır. Sabit bir $y$ ve sabit indisler için bunun olasılığı $(V/q^n)^{L+1}$'dir, çünkü kelimeler bağımsızdır. $q^n$ merkez ve $\binom{M}{L+1} \le M^{L+1}/(L + 1)!$ indis kümesi vardır. $M$'deki üs pozitiftir, dolayısıyla $M \le 2q^{(1 - h_q(\rho) - \varepsilon)n}$'dir. Bu olaylardan en az birinin gerçekleşmesi olasılığı, en çok olasılıklarının toplamıdır. Demek ki en çok şudur:
$$ q^n \cdot \frac{2^{L+1}}{(L + 1)!} \, q^{(1 - h_q(\rho) - \varepsilon) n (L + 1)} \, q^{(h_q(\rho) - 1) n (L + 1)} = \frac{2^{L+1}}{(L + 1)!} \, q^{n - \varepsilon n (L + 1)} . $$ {#eq:ldec-union}
$L \ge 1$ olduğu için kesir en çok 2'dir. $L \ge 1/\varepsilon$ olduğu için $\varepsilon (L + 1) \ge 1 + \varepsilon$'dur ve üs en çok $-\varepsilon n$'dir.

Şimdi iddia geçerli olsun. $C = \{X_1, \dots, X_M\}$ kümesinin her yuvarda en çok $L$ elemanı vardır. $X_i$ etrafındaki yuvar, $X_j = X_i$ olan her $j$ için $X_j$'yi içerir. Demek ki bir kelime en çok $L$ kez ortaya çıkar ve $|C| \ge M/L$'dir.
:::

Demek ki büyük $n$ için seçimlerin neredeyse hepsi, oranı en az $1 - h_q(\rho) - \varepsilon - (\log_q L)/n$ olan bir kod verir. Açık bir kod elde etmeyiz. Sonraki önerme, daha yüksek bir oranın olanaksız olduğunu söyler.

::: proposition prop:ldec-capacity-converse (Kapasitenin üstünde bazı listeler uzundur) {lean="none: rests on thm:chan-ball-entropy"}
$0 < \rho < \theta$ ve $0 < \varepsilon \le h_q(\rho)$ olsun. Öyle bir $n_0$ vardır ki $n \ge n_0$ için şu geçerlidir. $C \subseteq A^n$'nin en az $q^{(1 - h_q(\rho) + \varepsilon)n}$ kelimesi varsa, yarıçapı $\lfloor \rho n \rfloor$ olan en az bir yuvar en az $q^{\varepsilon n/2}$ kod kelimesi içerir.
:::

::: proof
$e = \lfloor \rho n \rfloor$ olsun. $|C \cap B(y, e)|$'nin bütün $y \in A^n$ üzerinden ortalaması, @eq:ldec-average içindeki gibi, $|C| \, V_q(n, e)/q^n$'dir. En az bir $y$ için değer en az ortalama kadardır. @thm:chan-ball-entropy gereğince ortalama en az şudur:
$$ \frac{1}{n + 1} \, q^{(h_q(e/n) - h_q(\rho) + \varepsilon) n} . $$
Şimdi $e/n \to \rho$ olur ve $h_q$ süreklidir. Büyük $n$ için $h_q(e/n) \ge h_q(\rho) - \varepsilon/4$ ve $n + 1 \le q^{\varepsilon n/4}$'tür ve ortalama en az $q^{\varepsilon n/2}$'dir.
:::

İki sonuç tek bir sayıda buluşur. $1 - h_q(\rho)$ oranına, konumların $\rho$ kesrine kadar hata için **listeyle çözme kapasitesi** (list decoding capacity) denir.

::: example ex:ldec-capacity (Bitlerin beşte biri yanlış)
$q = 2$ ve $\rho = 0.2$ olsun. Listeyle çözme kapasitesi $1 - h(0.2) \approx 0.278$'dir. Konumların $0.2$ kesrine kadar hatayı yalnızca bir yanıtla düzeltmek için bir kodun göreli uzaklığının $0.4$'ten büyük olması gerekir. @prop:ldec-elias-bassalygo gereğince böyle kodların oranları limitte en çok $1 - h(J_2(0.4)) \approx 0.150$'dir. Demek ki listeler oranın neredeyse iki katına izin verir.
:::

Büyük $q$ için entropi fonksiyonu neredeyse birim fonksiyondur. @eq:cbd-large-q gereğince
$$ 1 - \rho - \frac{1}{\log_2 q} \le 1 - h_q(\rho) \le 1 - \rho . $$ {#eq:ldec-large-q}
Demek ki $R$ oranı ve büyük $q$ için hataların kesri $1 - R$'ye yakın olabilir. Tek türlü çözme, Singleton sınırı gereğince $(1 - R)/2$'de durur. @fig:ldec-tradeoff kapasiteyi sonraki kısımların algoritmalarıyla karşılaştırır.

::: figure fig:ldec-tradeoff {fig=d5-ldec-tradeoff width=0.8}
Uzun Reed-Solomon kodları için ve büyük $q$ ile kapasite için, orana karşı hataların kesri. $R = 0.1$'de aşağıdan yukarıya: tek türlü çözme, Sudan algoritması için kestirim, onun kesin yarıçapı, Guruswami-Sudan algoritması ve kapasite.
:::

$1 - h(\rho)$ sayısı @thm:chan-shannon-bsc teoremindeki sınırdır da. Orada hatalar rastgeledir ve çözücü yalnızca bir yanıt verir. Burada $\rho n$ hatanın bütün örüntülerine izin vardır ve yanıt kısa bir listedir. P5 (Bilgi Teorisi) kanalların kapasitesini genel olarak inceler.

::: check chk:ldec-capacity
1. @thm:ldec-capacity teoreminde $q = 2$, $\rho = 0.1$ ve $\varepsilon = 0.03$ olsun. $L$'yi bulun. $h(0.1) \approx 0.469$ değeri verilmiştir. Büyük $n$ için kodun oranı nedir?
2. @thm:ldec-capacity teoreminin ispatı neden kelimeleri değil indisleri sayar?
3. Büyük bir alfabe üzerinde oranı $0.6$ olan bir kod, sabit bir $L$ ve bütün büyük $n$ için $(0.5, L)$-listeyle çözülebilir olabilir mi? @prop:ldec-capacity-converse önermesini küçük bir $\varepsilon \le h_q(0.5)$ ile kullanın.
:::
