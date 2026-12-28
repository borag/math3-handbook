---
title: İç çarpım ve iki vektör arasındaki açı
source: content/S23-vectors-and-complex-numbers/03-dot-product/index.md
source_hash: "d451748a"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir çocuk düz karın üzerinde bir kızağı çekiyor. İp yukarı doğru eğik olduğundan kızağa uygulanan çekme kuvveti biraz yukarıyı gösterir (@fig:dot-opening). Çekmenin yalnızca bir kısmı kızağı ileri doğru hareket ettirir. Yukarı doğru olan kısım kızağı biraz kaldırır ama kızak yükselmez ve bu kısım iş yapmaz. Çekmenin ne kadarı sayılır?

::: figure fig:dot-opening {fig=s23-dot-opening width=0.7}
İp boyunca uygulanan $\mathbf{F}$ çekme kuvveti ve kızağın $\mathbf{d}$ yer değiştirmesi. Kızağı ileri hareket ettiren yalnızca $\mathbf{F}$'nin $\mathbf{d}$ boyunca olan kısmıdır.
:::

Bunu cevaplamak için bir vektörün başka bir vektör boyunca ne kadar yöneldiğini ölçecek bir yola ihtiyacımız var. Bu bölüm onu kurar: sonucu bir sayı olan, iki vektörün çarpımı. Buna iç çarpım denir. İç çarpımla iki vektör arasındaki açıyı bileşenlerinden hesaplarız, dik açıları test ederiz ve bir vektörü, bir doğru boyunca olan kısım ile ona dik olan kısma ayırırız.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

1. iki vektörün iç çarpımını bileşenlerinden hesaplamak ve kurallarını kullanmak;
2. iki vektör arasındaki açıyı bulmak ve iki vektörün dik olup olmadığını test etmek;
3. bir vektörün başka bir vektör üzerindeki izdüşümünü hesaplamak ve bir vektörü, bir yön boyunca olan kısım ile ona dik olan kısma ayırmak;
4. yarım çemberdeki açı gibi geometri bilgilerini iç çarpımla ispatlamak;
5. iç çarpımlı ifadelerden hangilerinin sayı, hangilerinin vektör olduğunu ve hangilerinin anlamsız olduğunu ayırt etmek.

## Başlamadan önce

Bölüm 1 ve 2'yi bilmeniz gerekir: bileşenleriyle vektörler, uzunluk, toplam ve katların kuralları. Önceki ciltlerden, $180^\circ$'ye kadar bir açının kosinüsünü ve bir üçgen için $c^2 = a^2 + b^2 - 2ab\cos\gamma$ kosinüs teoremini bilmeniz gerekir.

::: note {for=teachers}
İç çarpım, Kısım 1'de bileşenlerle ve motivasyon olarak iş ile tanımlanır; geometrik anlamı Kısım 3'te kosinüs teoreminden ispatlanır. Bazı kitaplar bunun tersi yolu izler. En sık görülen güçlük, iç çarpımın bir vektör sanılmasıdır: ya $(u_1 v_1, u_2 v_2)$ listesi olarak ya da $\mathbf{u} \cdot \mathbf{v} \cdot \mathbf{w}$ gibi ifadelerde. @pit:dot-is-a-number ve @exr:dot-number-or-vector bunu ele alır; sınıf, bir iç çarpım göründüğünde her seferinde “bir sayı” demelidir. İkinci güçlük bir üçgendeki açıdır: iki ok da köşeden başlamalıdır (@pit:dot-tails). Kısım 4, Bölüm 4'teki bir noktanın bir doğruya uzaklığı konusunu hazırlar.
:::
