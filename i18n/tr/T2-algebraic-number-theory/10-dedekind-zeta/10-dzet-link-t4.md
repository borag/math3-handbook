---
title: "Bağlantı: eliptik eğriler"
source: content/T2-algebraic-number-theory/10-dedekind-zeta/10-dzet-link-t4.md
source_hash: "c1558d1d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, eliptik eğriler üzerine olan T4 cildinin okurları içindir. Sonraki bölümler ona bağlı değildir. Sınıf sayısı formülünün orada, genel olarak kimsenin ispatlamadığı ünlü bir akrabası vardır.

## Bir eğri için aynı biçim {#sec:dzet-link-curves link=T4}

$\mathbb{Q}$ üzerindeki bir $E$ eliptik eğrisi $y^2 = x^3 + ax + b$ denklemiyle verilir ve rasyonel noktaları sonlu üreteçli bir değişmeli grup oluşturur. $p$ asalları modülünde noktalarının sayıları, $p$'nin parçalanışının $\zeta_K(s)$'ye girdiği gibi, bir $L(E, s)$ Euler çarpımına girer. Burada ilginç nokta $s = 1$'dir.

Birch ve Swinnerton-Dyer, bir bilgisayarda birçok eğri için, $p$ modülündeki sayımları grubun rankıyla karşılaştırdılar. $L(E, s)$'nin $s = 1$'de, mertebesi rank olan bir sıfırı olduğu sanısını öne sürdüler [@birch1965]. Tam sanı baş katsayıyı da verir [@silverman2009]. Onun terimleri @eq:dzet-at-zero eşitliğininkilerin yanında durur:

| $K$ sayı cismi | $E$ eliptik eğrisi |
| --- | --- |
| $s = 0$'da $\zeta_K(s)$ | $s = 1$'de $L(E, s)$ |
| $\mathcal{O}_K^\times$ birimler grubu | $E(\mathbb{Q})$ rasyonel noktalar grubu |
| sıfırın mertebesi: $r_1 + r_2 - 1$ rankı | sıfırın mertebesi: $E(\mathbb{Q})$'nun rankı |
| $R_K$ regülatörü | noktaların yüksekliklerinden gelen bir regülatör |
| $h_K$ sınıf sayısı | sonlu olduğu sanılan bir grubun mertebesi |
| sonlu mertebeli birimlerin sayısı $w_K$'ye bölme | sonlu mertebeli noktaların sayısının karesine bölme |

Eğri tarafında iki çarpan daha vardır: bir periyodun uzunluğu ve sonlu sayıda asalın her biri için birer tam sayı.

Sayı cismi için her satır bir teoremdir. Eğri için beşinci satırdaki sonluluğun bile, Aralık 2026 itibarıyla, genel olarak hakem değerlendirmesinden geçmiş bir ispatı yoktur. OpenAI'ın 19 Aralık 2026 tarihli bir ön baskısı, onu bir sayı cismi üzerindeki her eliptik eğri için öne sürüyor [@openai2026dd]. Bu satırlar yazılırken ön baskı hakem değerlendirmesinden geçmemiştir ve bu bölüm onu kullanmaz.
