---
title: "De Giorgi-Nash-Moser teoremi"
source: content/N11-elliptic-equations/09-de-giorgi-nash-moser/index.md
source_hash: "a187a9e5"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

İki metalin tanelerini rastgele karıştırın, onları bir levha hâlinde presleyin ve karşılıklı iki kenarı farklı sıcaklıklarda tutun. İletkenlik taneden taneye sıçrar. Türevi yoktur ve sürekli değildir. Sıcaklık ne ölçüde pürüzsüz olabilir?

Son bölümlerin bütün kestirimleri katsayıların pürüzsüzlüğünü ölçtü. Levha için hiçbir şey söylemezler. Ama resim yabanıl görünmüyor.

::: figure fig:edg-opening {fig=n11-edg-opening width=0.95}
(a) $16 \times 16$ taneli bir kare. İletkenlik beyaz tanelerde $1$, gölgeli tanelerde $9$'dur. (b) Sol kenarda $u = 0$, sağ kenarda $u = 1$ ise ve öteki iki kenardan ısı akmıyorsa $u$ sıcaklığının düzey eğrileri. Eğrilerin köşeleri vardır, ama hiçbiri kopmaz ve bir noktada yığılmazlar.
:::

Bu bölümün teoremi bunun her zaman böyle olduğunu söyler. $-\operatorname{div}(A \nabla u) = 0$'ın bir zayıf çözümü Hölder süreklidir ve üs yalnızca $n$'ye ve iki eliptiklik sabitine bağlıdır. Tanelerin deseni önemli değildir ve $A$'nın hiçbir sürekliliği gerekmez.

De Giorgi bunu 1957'de ispatladı. Nash onu bağımsız olarak, başka bir yoldan ispatladı ve Moser 1960'ta üçüncü bir ispat verdi. Teorem, Hilbert'in 1900 tarihli bir sorusunun cevabındaki eksik adımdı ve ikiden çok değişkenli doğrusal olmayan denklemlerin teorisini açtı. Bu bölümde De Giorgi'nin ve Moser'in ispatları vardır. Çözüm için yalnızca bir eşitsizliğe, Caccioppoli'ninkine ihtiyacımız vardır, ama onu sonsuz sayıda yükseklikte kullanırız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir çözümün tekil bir nokta yakınındaki üssünü bulmak ve genel olarak neden daha iyisinin geçerli olmadığını söylemek;
- bir çözümü, De Giorgi yinelemesiyle, karesel ortalamasıyla sınırlamak;
- bir çözümün salınımının yuvardan yuvara sabit bir çarpanla azaldığını göstermek;
- pozitif çözümler için Harnack eşitsizliğini ispatlamak ve kullanmak;
- bir çözümün sınıra kadar sürekli olup olmadığına karar vermek;
- düzenli enerjileri en küçük yapan fonksiyonların pürüzsüz olduğunu ispatlamak;
- küçük ölçekli bir karışımın iletkenliğini hesaplamak.

## Ön koşullar

Bölüm 1 ve 2'den: kesme (@lem:esb-truncation), sıfır sınır değerleri (@prop:esb-zero-rules), Sobolev ve Poincaré eşitsizlikleri (@thm:esm-sobolev, @thm:esm-poincare-wirtinger). Bölüm 3'ten: $a_0$ ve $a_1$ sabitleri (@def:ewk-elliptic) ve $f - \operatorname{div} F$ fonksiyonelleri (@prop:ewk-dual). Bölüm 4'ten: Caccioppoli eşitsizliği (@prop:edq-caccioppoli) ve fark bölümleri (@prop:edq-quotients). Bölüm 5'ten: zayıf alt çözümler (@sec:emx-weak-solutions). Bölüm 6'dan, yalnızca @sec:edg-hilbert için: @thm:esc-divergence ve @thm:esc-higher. Bölüm 7'den, yalnızca @sec:edg-harnack için: @lem:ecz-exponential. Dizilerin limitleri için zayıf kompaktlığı (@thm:wtop-reflexive-ball), @thm:esm-rellich-kondrachov ve @thm:asc-arzela-ascoli teoremlerini kullanırız.

Bu bölümde $n \ge 2$'dir. $1$ boyutunda, sağ tarafı olmayan bir çözümün $A u'$ akısı sabittir, dolayısıyla $u$ Lipschitz'dir. $A$ matrisi @eq:ewk-elliptic koşulunu $a_0$ ve $a_1$ sabitleriyle sağlar. Ölçülebilirdir, simetrik olması gerekmez ve onun hakkında başka hiçbir şey bilinmez. $p > 0$, $0 < |E| < \infty$ olan bir $E$ kümesi ve $E$ üzerinde ölçülebilir bir $v$ fonksiyonu için $m_p(v, E)$ şöyle tanımlansın:
$$ m_p(v, E) = \Big( \frac{1}{|E|} \int_E |v|^p \, dx \Big)^{1/p} . $$ {#eq:edg-mean}
Hölder eşitsizliği gereğince $m_p(v, E)$, $p$ ile artar. $\sup$ ve $\inf$ sözcükleri esas supremum ve esas infimum demektir.
