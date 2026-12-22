---
title: Ağaçlar ve Zorn lemması
source: content/F2-logic/04-propositional-completeness/07-psc-zorn.md
source_hash: "2df9a1f2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

## Çizgeler için König lemması ve herhangi bir küme için Lindenbaum lemması {#sec:psc-zorn-link link=D1,A2}

Bu kısım, bölümü D1'deki ağaçlara ve A2'deki [[zorns-lemma|Zorn lemmasına]] bağlar. Kitabın geri kalanı bu kısma dayanmaz. Yalnızca Bölüm 7, bu kısmın ikinci yarısını herhangi büyüklükteki diller için kullanır.

König lemması, ikili dizgiler ağaçları yerine D1'deki [[rooted-tree|köklü ağaçlar]] için de geçerlidir (@def:rooted-tree). $T$, sonsuz sayıda köşesi olan ve her köşesinin sonlu sayıda çocuğu bulunan bir köklü ağaç olsun. Bir köşenin altında sonsuz sayıda köşe varsa, yani sonsuz sayıda köşenin köke giden yolu o köşeden geçiyorsa, o köşeye büyük deyin. Kök büyüktür. Büyük bir $u$ köşesinin sonlu sayıda çocuğu vardır ve $u$'nun altındaki, $u$ dışındaki her köşe bir çocuğun altında yer alır. Sonlu kümelerin sonlu birleşimi sonludur, bu yüzden $u$'nun çocuklarından biri büyüktür. Kökten başlayıp her adımda büyük bir çocuk seçmek sonsuz bir yol verir. Köşeler sayılabilir olduğunda, köşelerin sabit bir listesinde ilk büyük çocuğu seçeriz. @thm:psc-konig ispatında da $0$, $1$'den önce seçilmişti. Daha büyük ağaçlarda her adımdaki seçim, seçim aksiyomunu kullanır.

Çocuklarla ilgili koşul kaldırılamaz. Kökün $c_1, c_2, \dots$ çocukları olsun ve her $c_n$ köşesinden $n$ köşeli bir yol sarksın. Bu ağaç sonsuzdur ve kökten çıkan her yol sonludur. İkili dizgiler ağacı, en çok iki çocuk durumudur. @sec:psc-konig sonundaki döşeme ağacında, $k$ karoluk bir küme, bir düğüme en çok $k^N$ çocuk verir. Burada $N$, sonraki karenin yeni hücrelerinin sayısıdır.

Lindenbaum lemması, sayılabilir olsun ya da olmasın, herhangi bir değişken kümesi için geçerlidir. Formüller, Bölüm 1'deki gibi, herhangi büyüklükteki bir $V$ değişken kümesinden kurulur. Bu bölümün kuralları ve tanımları değişmez.

::: theorem thm:psc-lindenbaum-zorn (Herhangi bir değişken kümesi için Lindenbaum lemması)
Değişkenler herhangi bir $V$ kümesi olsun. Her tutarlı formül kümesi, bir maksimal tutarlı kümenin içinde yer alır.
:::

::: proof
$\Gamma$ tutarlı olsun ve $P$, $\Gamma$'yı içeren tutarlı kümelerin $\subseteq$ ile sıralanmış kümesi olsun. $\Gamma \in P$ olduğundan $P$ boş değildir. $C$, $P$ içinde boş olmayan bir [[chain-in-order|zincir]] olsun (@def:fld-chain) ve $U$ üyelerinin birleşimi olsun. $U \vdash \bot$ ise $U$'nun sonlu bir $\{\psi_1, \dots, \psi_k\}$ alt kümesi $\bot$'u türetir. Her $\psi_i$, $C$'nin bir $C_i$ üyesinde yer alır ve $C$ bir zincir olduğundan $C_1, \dots, C_k$ içinden biri ötekilerin hepsini içerir. Bu üye, zayıflatma ile $\bot$'u türetir, bu yanlıştır. Böylece $U$ tutarlıdır, $U \in P$ olur ve $U$, $C$'nin bir üst sınırıdır. Zorn lemması (@thm:fld-zorn) gereğince $P$'nin bir maksimal elemanı $\Gamma^*$ vardır. Bir $\varphi \notin \Gamma^*$ için $\Gamma^* \cup \{\varphi\}$ tutarlı olsaydı, $P$'nin daha büyük bir üyesi olurdu. Demek ki $\Gamma^*$ maksimal tutarlıdır.
:::

::: lean thm:psc-lindenbaum-zorn
:::

Doğruluk lemmasının, tamlığın ve kompaktlığın ispatları $V$'nin sayılabilir olduğunu kullanmaz. @thm:psc-lindenbaum yerine @thm:psc-lindenbaum-zorn alındığında bunlar herhangi bir değişken kümesi için geçerlidir. O zaman @ex:psc-four-colors örneğindeki harita herhangi sayıda ülkeye sahip olabilir ve sonlu alt çizgelerinin her biri $k$ renkle boyanabiliyorsa sonsuz bir çizge de $k$ renkle boyanabilir (@exr:psc-three-colors). Bölüm 7, herhangi büyüklükteki birinci mertebeden diller için aynı ispatı kullanır.
