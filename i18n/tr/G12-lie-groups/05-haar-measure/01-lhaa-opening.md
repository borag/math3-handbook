---
title: "Rastgele bir dönme"
source: content/G12-lie-groups/05-haar-measure/01-lhaa-opening.md
source_hash: "eaaad252"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathbb{R}^3$'ün her dönmesi, bir $\mathbf{n}$ birim vektörü çevresinde $\theta \in [0, \pi]$ açılı bir $R(\mathbf{n}, \theta)$ dönmesidir. Bir dönmeyi rastgele seçmek istiyoruz. Seçim adil olmalıdır: bir arkadaşımız her sonucu sabit tutulan bir $h$ dönmesiyle çarparsa sonuçların istatistiği aynı kalır.

**İlk deneme.** $\mathbf{n}$'yi $S^2$ küresi üzerinde düzgün, $\theta$'yı da $[0, \pi]$ üzerinde düzgün dağılımla seçin. O zaman açının en çok $10^\circ$ olma olasılığı $1/18 \approx 0.0556$'dır. Şimdi $h$ düşey eksen çevresinde $90^\circ$ açılı dönme olsun ve $hg$ çarpımlarına bakın. $hg$ çarpımının açısı ancak ve ancak $g$, $h^{-1}$ ile açısı en çok $10^\circ$ olan bir dönmenin çarpımıysa en çok $10^\circ$'dir. O zaman $g$'nin açısı $80^\circ$ ile $100^\circ$ arasındadır ve ekseni kürenin küçük bir parçasındadır. Olasılık yalnızca yaklaşık $0.00028$'dir. Demek ki seçim adil değildir.

**Adil bir seçim.** Birim kuaterniyonlara geçeriz. @thm:lgp-su2-so3 gereğince $S^3$'ten $SO(3)$ üzerine bir $\rho$ homomorfizması vardır ve
$$ \rho(q) = R(\mathbf{n}, \theta) \qquad \text{şunun için: } q = \cos\tfrac{\theta}{2} + \sin\tfrac{\theta}{2} \, \mathbf{n} . $$ {#eq:lhaa-quaternion}
$q$'yu $S^3$ üzerinde düzgün dağılımla, yani kürenin $\sigma$ yüzey ölçüsünün $2\pi^2$ toplam kütlesine bölünmüşüyle seçin. Bir $p$ birim kuaterniyonu için $q \mapsto pq$ dönüşümü $\mathbb{R}^4$ üzerinde doğrusaldır ve uzunluğu korur. Demek ki $\sigma$'yı korur (@thm:cvar-polar). O hâlde $pq$'nun dağılımı $q$'nunkiyle, $\rho(p)\rho(q)$'nun dağılımı da $\rho(q)$'nunkiyle aynıdır. Her $h \in SO(3)$ bir $\rho(p)$'dir, dolayısıyla bu seçim adildir.

::: example ex:lhaa-angle (Rastgele bir dönmenin açısı)
Açının dağılımı nedir? $\psi = \theta/2$ olsun. $S^3$'ün, $\psi \in (0, \pi)$ sabit tutulduğunda elde edilen $q = \cos\psi + \sin\psi \, \mathbf{n}$ noktaları, yarıçapı $\sin\psi$ ve alanı $4\pi\sin^2\psi$ olan bir küre oluşturur. $\mathbf{n}$'nin sabit tutulduğu eğriler bu küreleri dik açıyla ve $1$ hızıyla keser. Demek ki $S^3$'ün $\psi$ ile $\psi + d\psi$ arasındaki parçasının ölçüsü $4\pi\sin^2\psi \, d\psi$'dir ve $\psi$'nin yoğunluğu $[0, \pi]$ üzerinde $\frac{2}{\pi}\sin^2\psi$'dir.

$2\psi > \pi$ ise $\mathbf{n}$ çevresinde $2\psi$ açılı dönme, $-\mathbf{n}$ çevresinde $2\pi - 2\psi$ açılı dönmedir. Demek ki $\theta \in [0, \pi]$ açısı hem $\psi = \theta/2$'den hem de $\psi = \pi - \theta/2$'den gelir. Yoğunluğu şudur:
$$ 2 \cdot \tfrac12 \cdot \tfrac{2}{\pi}\sin^2\tfrac{\theta}{2} = \frac{1 - \cos\theta}{\pi} , \qquad 0 \le \theta \le \pi . $$ {#eq:lhaa-angle}
O hâlde açının en çok $t$ olma olasılığı $(t - \sin t)/\pi$'dir. $t = 10^\circ = 0.174533$ için bu $0.000282$'dir, $0.0556$ değildir. Açının ortalaması $\frac{1}{\pi}\int_0^\pi \theta(1 - \cos\theta) \, d\theta = \frac{\pi}{2} + \frac{2}{\pi} \approx 2.2074$, yani $126.48^\circ$'dir.
:::

Eksen küre üzerinde düzgün dağılmıştır ve açıdan bağımsızdır. Demek ki ilk denemede eksen doğru, açı yanlıştı.

Başka bir adil dağılım var mıdır? Sonraki kısım, yalnız bir tane olduğunu ve her Lie grubunda bir tane bulunduğunu gösterir.

::: check chk:lhaa-opening
1. Adil dağılımda, $90^\circ$'den büyük bir açı daha küçük bir açıdan daha mı olasıdır? Olasılığı bulun.
2. Hangi rastgele $q \in S^3$ noktaları açısı en çok $10^\circ$ olan bir dönme verir?
3. Arkadaşımız sağdan çarpsın, yani $hg$ yerine $gh$ olsun. $S^3$ ile yapılan seçim yine adil midir?
:::
