---
title: "Bağlantı: tek tepeli diziler"
source: content/A9-lie-algebras/02-sl2-representations/09-sltw-link-d2.md
source_hash: "731c2a7f"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Sayımdan gelen bir sayı dizisi, bir modülde bir paritedeki ağırlıkların katlılıklarının listesi ise, önce yükselmek sonra alçalmak zorundadır. Bu kısım bu fikri bir kutudaki bölüntülere uygular.

## Bir kutudaki bölüntüler {#sec:sltw-link-d2-box link=D2}

D2'deki @thm:qan-partitions-in-box gereğince, $\binom{a + b}{a}_q$ [[gaussian-binomial|Gauss binom katsayısında]] $q^s$'nin katsayısı, $s$'nin $a \times b$ kutusuna sığan, yani en çok $a$ parçalı ve her parçası en çok $b$ olan bölüntülerinin $p(s)$ sayısıdır. $3 \times 3$ kutusu için
$$ \binom{6}{3}_q = 1 + q + 2q^2 + 3q^3 + 3q^4 + 3q^5 + 3q^6 + 2q^7 + q^8 + q^9 , $$ {#eq:sltw-box-three}
ve $q = 1$'de toplam $20 = \binom{6}{3}$'tür (@fig:sltw-gaussian).

::: figure fig:sltw-gaussian {fig=a9-sltw-gaussian width=0.95}
$3 \times 3$ kutusundaki $20$ bölüntü, büyüklüğe göre sütunlar hâlinde. Sütunlarda $1, 1, 2, 3, 3, 3, 3, 2, 1, 1$ bölüntü vardır. $s$'nin bir bölüntüsünün $S^3V(3)$ modülündeki ağırlığı $9 - 2s$'dir.
:::

$p(s) = p(ab - s)$ simetrisi @prop:qan-symmetry önermesidir. Bir bölüntünün kutudaki tümleyeninden gelir. $p$'nin ortaya kadar yükseldiğini göstermek daha zordur. Bu, D2'nin ispatsız ifade ettiği Sylvester teoremi, @thm:qan-unimodal teoremidir.

## Bölüntüler üzerinde bir etki {#sec:sltw-link-d2-action link=D2}

Stanley [@stanley1980] ve Proctor [@proctor1982] teoremi $\mathfrak{sl}_2$'nin bir etkisiyle ispatlar. Asıl adım, tabanı kutudaki bölüntüler olan ve ağırlığı büyüklük olan bir modül kurmaktır.

@eq:sltw-symmetric-action etkisiyle $S^aV(b)$ modülünü alın. $v_0, \dots, v_b$, $V(b)$'nin standart tabanı olsun. @thm:wedge-symmetric-basis gereğince $b \ge i_1 \ge i_2 \ge \dots \ge i_a \ge 0$ olan $v_{i_1}v_{i_2} \cdots v_{i_a}$ çarpımları $S^aV(b)$'nin bir tabanını oluşturur. Böyle bir indis listesi, $0$ indisleri atıldığında, en çok $a$ parçalı ve her parçası en çok $b$ olan bir bölüntüdür. Demek ki kutudaki $\pi$ bölüntüsüne ait çarpım için $v_\pi$ yazın. $v_i$'nin ağırlığı $b - 2i$ olduğundan
$$ hv_\pi = \sum_{j=1}^{a} (b - 2i_j)\, v_\pi = (ab - 2\lvert \pi \rvert)\, v_\pi . $$ {#eq:sltw-box-weight}

Demek ki $h$ bu taban üzerinde köşegendir ve $ab - 2s$ ağırlığının katlılığı $p(s)$'dir. Şimdi ispatı @prop:sltw-symmetric bitirir. Bu önerme, $\lambda \ge 0$ için $n_{\lambda + 2} \le n_\lambda$ olduğunu söyler. $\lambda = ab - 2s$ ile bu şudur:
$$ p(s - 1) \le p(s) \qquad \text{şunun için: } 1 \le s \le ab/2 , $$
ve $n_{-\lambda} = n_\lambda$ eşitliği $p(ab - s) = p(s)$'dir. Demek ki $p$ ortaya kadar yükselir, sonra alçalır. Bu, $n = a + b$ ve $k = a$ ile @thm:qan-unimodal teoremini ispatlar.

@eq:sltw-symmetric-action ve @eq:sltw-action gereğince $f$ operatörü, bir bölüntüye olanaklı bütün biçimlerde bir hücre ekleyerek etki eder:
$$ fv_\pi = \sum_{\pi'} (\text{pozitif bir tam sayı}) \cdot v_{\pi'} , $$
burada toplam, kutunun içinde, $\pi$'den bir hücre daha eklenerek elde edilen $\pi'$ bölüntüleri üzerindendir. Örneğin $3 \times 3$ kutusunda $f$, $v_2v_0v_0$'ı $3v_3v_0v_0 + 2v_2v_1v_0$'a, $v_1v_1v_0$'ı ise $4v_2v_1v_0 + v_1v_1v_1$'e gönderir. @exr:sltw-partitions-in-a-box katsayıları hesaplar ve daha güçlü bir sonuç çıkarır.

::: example ex:sltw-cubic-power (3 çarpı 3 kutusunun modülü)
$a = b = 3$ için $9, 7, 5, 3, 1$ ağırlıklarının katlılıkları $1, 1, 2, 3, 3$'tür. @eq:sltw-multiplicity gereğince $a_9 = 1$, $a_7 = 0$, $a_5 = 1$, $a_3 = 1$ ve $a_1 = 0$'dır. Demek ki
$$ S^3V(3) \cong V(9) \oplus V(5) \oplus V(3), \qquad 20 = 10 + 6 + 4 . $$
@eq:sltw-box-three cinsinden, üç toplam terimi $1 + q + \dots + q^9$, $q^2 + \dots + q^7$ ve $q^3 + \dots + q^6$ olan üç dizidir.
:::

## Tek tepeliden fazlası {#sec:sltw-link-d2-sperner link=D2}

Bir diyagramı köşegenine göre yansıtmak $a \times b$ kutusunu $b \times a$ kutusuna götürür. Demek ki $S^aV(b)$ ve $S^bV(a)$'nın katlılıkları aynıdır ve @prop:sltw-complete-reducibility gereğince izomorfturlar. Bu izomorfizmaya Hermite karşılıklılığı denir. $a = 2$ ve $b = 3$ için bu, boyutu $10$ olan $S^2V(3) \cong S^3V(2) \cong V(6) \oplus V(2)$ olduğunu söyler.

Stanley bu etkiyi daha güçlü bir önerme için kullandı. Kutudaki bölüntüleri diyagramların kapsamasına göre sıralayın. Hiçbirinin bir başkasını içermediği bir bölüntü kümesine antizincir denir. Aynı $s$ büyüklüğündeki bütün bölüntüler, $p(s)$ elemanlı bir antizincir oluşturur.

Stanley teoremi, $a \times b$ kutusundaki hiçbir antizincirin $p(\lfloor ab/2 \rfloor)$'den fazla elemanı olmadığını söyler [@stanley1980].

@exr:sltw-partitions-in-a-box onu $f$ operatörüyle ispatlar.

::: check chk:sltw-link-d2
1. $2 \times 2$ kutusundaki bölüntüleri büyüklüğe göre listeleyin ve $S^2V(2)$'yi parçalarına ayırın.
2. $S^aV(b)$'de boş bölüntünün ağırlığı nedir ve ilkel vektör hangisidir?
3. $b = 4$ için $S^2V(b)$'nin toplam terimleri hangileridir?
:::
