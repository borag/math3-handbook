---
title: "Zayıf çözümler ve Lax-Milgram teoremi"
source: content/N11-elliptic-equations/03-weak-solutions/index.md
source_hash: "9582dd07"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir evin duvarı tuğladan ve köpükten yapılmıştır. İçerisi sıcak, dışarısı soğuktur. Isı iletimi denkleminde $A(x)$ iletkenliği vardır ve $A$, tuğlanın bittiği yerde sıçrar. Orada sıcaklığın bir köşesi vardır, dolayısıyla denklem klasik anlamda sağlanamaz. Ama duvarın bir sıcaklığı vardır ve biz onu hesaplamak istiyoruz.

Çıkış yolu, bir çözümden daha azını istemektir: çözümün yalnız bir zayıf türevi vardır ve denklem, her test fonksiyonuna karşı integral alındıktan sonra sağlanır. Bu bölüm, böyle çözümler için varlığın kolay olduğunu gösterir. N7'nin Hilbert uzayları üzerine tek bir teoremi, Lax-Milgram teoremi, varlığı bütün sınırlı ölçülebilir katsayılar için bir seferde verir.

::: figure fig:ewk-opening {fig=n11-ewk-opening width=0.95}
İletkenlikleri $1$ ve $4$ olan iki katmanlı bir duvar. (a) Sıcaklık. Süreklidir ve eğimi ek yerinde sıçrar. (b) $A$ iletkenliği, eğimin $|u'|$ büyüklüğü ve bunların, iki katmanda da aynı olan $q$ çarpımı.
:::

Yitirdiğimiz şey pürüzsüzlüktür: bir zayıf çözüm yalnızca $H^1$'in bir elemanı olarak bilinir. Bölüm 4, 6, 7 ve 9 pürüzsüzlüğü, katsayılar üzerindeki gitgide daha zayıf koşullar altında, adım adım geri kazanır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- eliptik bir denklemi zayıf biçimde yazmak ve katsayıların sıçradığı bir yüzeydeki koşulu bu biçimden okumak;
- sağ tarafta hangi verilere izin verildiğini söylemek ve bunları $f_0 - \operatorname{div} F$ olarak yazmak;
- Lax-Milgram teoremiyle varlığı ve tekliği, bir kestirimle birlikte, ispatlamak;
- çift doğrusal form koersif olmadığında Fredholm alternatifini kullanmak;
- Dirichlet, Neumann ve Robin koşullarını uzayın ya da formun içine koymak;
- katsayılar yakınsadığında ya da salındığında çözümlere ne olduğunu söylemek;
- bir zayıf çözümü sonlu elemanlarla hesaplamak ve hatayı öngörmek.

## Ön koşullar

Bölüm 1'den: $H^1(U)$ ve $H_0^1(U)$ uzayları (@def:esb-sobolev-space), izler (@thm:esb-trace) ve kısmi integrasyon (@cor:esb-green). Bölüm 2'den: kompaktlık (@thm:esm-rellich-kondrachov) ve Poincaré-Wirtinger eşitsizliği (@thm:esm-poincare-wirtinger). N7'den: Lax-Milgram teoremi (@thm:hilb-lax-milgram), Galerkin yöntemi (@prop:hilb-galerkin) ve Fredholm alternatifi (@thm:fred-alternative). N9'dan: sıfır sınır değerleri için Poincaré eşitsizliği (@prop:psv-poincare).

$U$, $n \ge 1$ olmak üzere $\mathbb{R}^n$'nin boştan farklı bir açık alt kümesidir. N9'daki gibi $D(u, v) = \int_U \nabla u \cdot \nabla v \, dx$ yazarız ve indissiz $\lVert \cdot \rVert$, $L^2(U)$'nun normudur. Sınırlı $U$ için $d$, $U$'yu aralarına alan iki paralel düzlemin uzaklığı olsun. O zaman @prop:psv-poincare gereğince her $u \in H_0^1(U)$ için $\lVert u \rVert \le \frac d\pi \lVert \nabla u \rVert$'dur ve dolayısıyla şu geçerlidir:
$$ \lVert u \rVert_{H^1(U)}^2 \le \Big( 1 + \frac{d^2}{\pi^2} \Big) \lVert \nabla u \rVert^2 \qquad \text{şu fonksiyonlar için: } u \in H_0^1(U) . $$ {#eq:ewk-poincare}
