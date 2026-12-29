---
title: Çekirdeksiz bir sınır
source: content/N15-several-complex-variables/05-l2-estimates/01-dbar-opening.md
source_hash: "98064bb7"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Düzlemde $\bar\partial$-denklemini bir çekirdek çözer. $f$, $\Delta$ birim diskinde kompakt destekli, $C^1$ sınıfından bir fonksiyon olsun. @eq:hart-transform ile verilen Cauchy dönüşümü, $\frac{\partial u}{\partial \bar z} = f$ olan bir $u$ fonksiyonudur. $z \in \Delta$ için $\Delta$ diski $D(z, 2)$ diskinin içindedir, dolayısıyla şu geçerlidir:
$$ \lvert u(z) \rvert \le \frac{\sup \lvert f \rvert}{\pi} \int_{D(z, 2)} \frac{d\lambda(\zeta)}{\lvert z - \zeta \rvert} = \frac{\sup \lvert f \rvert}{\pi} \cdot 2\pi \cdot 2 = 4 \sup \lvert f \rvert . $$ {#eq:dbar-disc-sup}
Sınır, diskin büyüklüğüne bağlıdır.

## Bütün düzlem

Bütün $\mathbb{C}$ üzerinde çekirdek işe yaramaz. $f = 1$ için $\frac{1}{\lvert z - \zeta \rvert}$'nin düzlem üzerindeki integrali sonsuzdur. Bir çözüm vardır, $u = \bar z$, ama bu sınırlı değildir.

Başka hiçbir çözüm de sınırlı değildir. $u$, $C^1$ sınıfından bir çözüm olsun. O zaman $h = u - \bar z$ bir tam fonksiyondur. $u$ sınırlıysa bir $C$ için $\lvert h(z) \rvert \le \lvert z \rvert + C$ olur ve Cauchy kestirimleri gereğince $h(z) = a + b z$'dir. $\lvert z \rvert = r$ çemberi üzerinde $\bar z + b z = \bar z (1 + b z^2 / r^2)$ sayılarının büyüklüğü $r \lvert 1 + b z^2 / r^2 \rvert$'dir. $z^2 / r^2$ noktası birim çemberi dolaşır, dolayısıyla onu $\lvert 1 + b z^2 / r^2 \rvert \ge 1$ olacak biçimde seçebiliriz. Demek ki her çemberin en az bir noktasında $\lvert u \rvert \ge r - \lvert a \rvert$'dır.

Bu yüzden başka bir yolla ölçüyoruz. @fig:dbar-weights içindeki gibi, uzak noktalara küçük bir ağırlık veriyor ve integralleri karşılaştırıyoruz. Kutupsal koordinatlarda şu geçerlidir:
$$ \int_{\mathbb{C}} \lvert \bar z \rvert^2 e^{-\lvert z \rvert^2} \, d\lambda = 2\pi \int_0^\infty r^3 e^{-r^2} \, dr = \pi , \qquad \int_{\mathbb{C}} \lvert 1 \rvert^2 e^{-\lvert z \rvert^2} \, d\lambda = 2\pi \int_0^\infty r e^{-r^2} \, dr = \pi . $$ {#eq:dbar-pi-pi}
$\bar z$ çözümünün ve 1 sağ tarafının ağırlıklı normları aynıdır.

## Bu bir rastlantı mı?

Ağırlığı, $t > 0$ olmak üzere, $e^{-t \lvert z \rvert^2}$ ile değiştirelim. $z \to z / \sqrt t$ değişken değiştirmesi şunu verir:
$$ \int_{\mathbb{C}} \lvert \bar z \rvert^2 e^{-t \lvert z \rvert^2} \, d\lambda = \frac{\pi}{t^2} , \qquad \int_{\mathbb{C}} e^{-t \lvert z \rvert^2} \, d\lambda = \frac{\pi}{t} . $$ {#eq:dbar-pi-t}
Şimdi oran $\frac1t$'dir. $t$ sayısı, $\varphi = t \lvert z \rvert^2$'nin $\frac{\partial^2 \varphi}{\partial z \, \partial \bar z}$ ikinci türevi, yani Levi formunun tek elemanıdır. Ağırlık ne kadar çok kıvrılırsa çözüm o kadar küçük olur.

Başka bir çözüm daha iyisini yapamaz. $h$ bir tam fonksiyon olsun. $z \, h(z)$ fonksiyonu 0'da 0'dır, dolayısıyla merkezi 0 olan her çember üzerindeki ortalaması 0'dır. Demek ki her $R$ için
$$ \int_{\lvert z \rvert < R} \lvert \bar z + h \rvert^2 e^{-t \lvert z \rvert^2} \, d\lambda = \int_{\lvert z \rvert < R} \lvert z \rvert^2 e^{-t \lvert z \rvert^2} \, d\lambda + \int_{\lvert z \rvert < R} \lvert h \rvert^2 e^{-t \lvert z \rvert^2} \, d\lambda $$ {#eq:dbar-pythagoras}
eşitliği geçerlidir, çünkü $\lvert \bar z + h \rvert^2 = \lvert z \rvert^2 + \lvert h \rvert^2 + 2 \operatorname{Re}(z h)$'dir. $R \to \infty$ için, bütün çözümler arasında en küçük normun $\bar z$'nin normu olduğunu ve $\bar z$'nin ağırlıklı uzayda tam fonksiyonlara ortogonal olduğunu görürüz.

Geriye iki soru kalır. $\int \lvert f \rvert^2 e^{-\lvert z \rvert^2} d\lambda < \infty$ olan her $f$'nin, şunu sağlayan bir $u$ çözümü var mıdır?
$$ \int_{\mathbb{C}} \lvert u \rvert^2 e^{-\lvert z \rvert^2} \, d\lambda \le \int_{\mathbb{C}} \lvert f \rvert^2 e^{-\lvert z \rvert^2} \, d\lambda \ ? $$ {#eq:dbar-question}
Ve çok değişkende, hiçbir çekirdek bilmediğimiz bölgeler üzerinde böyle bir sınır var mıdır?

İkisinin de cevabı evettir ve ispat hiçbir çözümü açıkça yazmaz. Bu, doğrusal cebirin bir ilkesidir. Bir $T$ matrisi için $T u = g$ denkleminin $\lvert u \rvert \le C$ olan bir çözümü, ancak ve ancak bütün $f$ vektörleri için $\lvert \langle g, f \rangle \rvert \le C \, \lvert T^* f \rvert$ ise vardır. Bu yüzden $u$'yu aramıyoruz. $T^*$ eşleniği için bir eşitsizlik ispatlıyoruz. $\bar\partial$ operatörünün eşleniği yine bir diferansiyel operatördür ve eşitsizlik kısmi integrasyondan gelir.

::: check chk:dbar-opening
1. $\mathbb{C}$ üzerinde $\frac{\partial u}{\partial \bar z} = 1$'in $u(1) = 0$ olan bir çözümünü bulun ve $\int \lvert u \rvert^2 e^{-\lvert z \rvert^2} d\lambda$'yı hesaplayın.
2. $f = z$ ve $u = z \bar z$ alın. @eq:dbar-question içindeki iki integrali hesaplayın. Eşitsizlik doğru mudur?
3. $T$, satırları $(1, 0)$ ve $(0, 0)$ olan matris ve $g = (0, 1)$ olsun. $T^* f$ için olan eşitsizlik hangi $f$'ler için geçerli değildir?
:::
