---
title: Gerçek projektif düzlemin topolojisi
source: content/G2-classical-geometry/08-projective-plane/06-rpp-topology.md
source_hash: "7bb74722"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

$\mathbb{RP}^2$ gerçek projektif düzlemi bir yüzeydir ve biçimi düzlemin biçiminden farklıdır. Bu kısımda onu resimlerle ve yollarla anlatırız. Bir topoloji dersi, yapıştırmayı bölüm topolojisiyle kesin hâle getirir.

## Kenarları yapıştırılmış bir disk

$\mathbb{R}^3$ içinde $0$'dan geçen her doğru, birim küre $S^2$'yi $v$ ve $-v$ olmak üzere iki zıt noktada keser. Yani $\mathbb{RP}^2$'nin bir noktası, $S^2$'nin bir antipodal nokta çiftidir ve $\mathbb{RP}^2$, her noktası kendi antipoduna yapıştırılmış küredir. $\mathbb{RP}^2$ içindeki bir yol, kürede bu yapıştırmaya göre okunan bir yoldur.

Her $\{ v, -v \}$ çiftinin, kürenin kapalı üst yarısında, yani $z \ge 0$ bölgesinde bir noktası vardır. $z \ne 0$ ise orada bir noktası vardır. $z = 0$ ise ekvator üzerinde iki noktası vardır. Kapalı üst yarıyı doğrudan aşağıya, $x^2 + y^2 \le 1$ diskine izdüşürün. O zaman $\mathbb{RP}^2$, @fig:rpp-disc-model içindeki resimde olduğu gibi, her $P$ sınır noktasının karşısındaki $P'$ sınır noktasına yapıştırıldığı kapalı disktir.

::: figure fig:rpp-disc-model {fig=g2-rpp-disc-model width=0.5}
Karşıt sınır noktaları yapıştırılmış bir disk olarak $\mathbb{RP}^2$. Bir çap boyunca uzanan gölgeli şeridin iki ucu, oklarda görüldüğü gibi yarım dönüşle yapıştırılmıştır, bu yüzden şerit bir Möbius şeridi olur. Renkli yarım elips, yapıştırılmış iki $P$ ve $P'$ noktasını birleştirir ve $\mathbb{RP}^2$'nin kapalı bir doğrusudur.
:::

Bu resimde $z = 0$ doğrusu, karşıt noktaların yapıştırıldığı sınır çemberidir. Diskin merkezinden geçen bir doğru, iki ucu yapıştırılmış bir çaptır. Diğer her doğru, sınıra iki karşıt noktada değen bir yarım elipstir. Her doğru kapalı bir halkadır ve herhangi iki doğru birbirini tam bir kez keser.

## Bir doğru ayırmaz

$\mathbb{R}^2$ içinde bir doğru düzlemi iki tarafa ayırır. $\mathbb{RP}^2$ içinde ayırmaz.

::: proposition prop:rpp-line-not-separating (Bir doğru projektif düzlemi ayırmaz)
$\ell$, $\mathbb{RP}^2$'nin bir doğrusu olsun. $\ell$ üzerinde olmayan herhangi iki nokta, $\mathbb{RP}^2$ içinde $\ell$ ile kesişmeyen bir yolla birleştirilebilir.
:::

::: proof
$\ell$ doğrusu, $\mathbb{R}^3$ içinde $0$'dan geçen bir düzlemdir. $\mathbb{R}^3$'ün bir dönmesi onu $z = 0$ düzlemine taşır. Bir dönme küreyi kendine, antipodal çiftleri antipodal çiftlere taşır. O hâlde $\ell$'nin $z = 0$ doğrusu olduğunu varsayabiliriz. Tümleyeni @def:rpp-affine-chart tanımındaki afin haritadır, yani $[x : y : 1]$ noktalarıdır. Böyle iki nokta olan $[x_0 : y_0 : 1]$ ve $[x_1 : y_1 : 1]$, şu yolla birleştirilir:
$$t \mapsto [(1 - t)x_0 + tx_1 : (1 - t)y_0 + ty_1 : 1], \qquad 0 \le t \le 1,$$
bu yolun bütün noktalarının son koordinatı $1$'dir. Kürede bu, açık üst yarıda bir yoldur.
:::

İki doğru ise $\mathbb{RP}^2$'yi ayırır. $z = 0$ ve $x = 0$ doğruları için tümleyen, $x \ne 0$ olan $[x : y : 1]$ noktalarının kümesidir ve iki yarı düzleme ayrılır. Haritada bunlar arasındaki bir yol $x = 0$ doğrusunu kesmek zorundadır. Haritadan çıkan bir yol ise $z = 0$ doğrusuyla kesişir.

## Möbius şeridi

Diskte $y = 0$ çapının çevresindeki $|y| \le \frac{1}{2}$ şeridini alın. Uçları sınır çemberinin iki yayıdır ve $(x, y) \mapsto (-x, -y)$ yapıştırması bir ucu diğerine yarım dönüşle taşır. Uçları yarım dönüşle yapıştırılmış bir şerit, bir Möbius şerididir. August Ferdinand Möbius, tek yüzlü bu yüzeyi 1865'te anlattı [@mobius1865].

Yani $\mathbb{RP}^2$'nin her doğrusunun, bir Möbius şeridi olan bir komşuluğu vardır. $y = 0$ doğrusu boyunca, $y > 0$ tarafını gösteren küçük bir okla bir kez yürüyün. Geri geldiğinizde ok $y < 0$ tarafını gösterir. Demek ki doğrunun yalnızca bir tarafı vardır ve bu, @prop:rpp-line-not-separating önermesini bir kez daha açıklar. Bir Möbius şeridi içeren yüzey yönlendirilebilir değildir, bu yüzden $\mathbb{RP}^2$ yönlendirilebilir değildir. Diskin geri kalanı $|y| \ge \frac{1}{2}$ olan iki kapaktır ve yapıştırma onları sınır yayları boyunca tek bir diskte birleştirir. Böylece $\mathbb{RP}^2$, sınır çemberleri boyunca yapıştırılmış bir Möbius şeridi ile bir disktir.

## Bir konik ve içi

$x^2 + y^2 = z^2$ koniği, $z \ne 0$ haritasında birim çemberdir. $z = 0$ doğrusuyla kesişmez. İçi, yani $x^2 + y^2 < z^2$ olan noktalar, haritanın açık bir diskidir. Dışı, yani $x^2 + y^2 > z^2$ olan noktalar, $z = 0$ doğrusunun tamamını içerir ve bir Möbius şeridi olur. Yani bir konik $\mathbb{RP}^2$'yi ayırır, ama iki tarafının biçimi farklıdır. Bölüm 9, noktası olan bütün dejenere olmayan gerçek koniklerin $\mathbb{RP}^2$ içinde birbirine benzediğini gösterir, bu yüzden her birinin içi bir disk, dışı bir Möbius şeridi olur. Düzlemin hiperbolü ve parabolü, sonsuzdaki doğruyla kesişen bu tür koniklerdir.

::: check chk:rpp-topology
1. Disk modelinde $(\frac{3}{5}, \frac{4}{5})$ sınır noktası hangi noktaya yapıştırılmıştır?
2. $y = 0$ doğrusu, $\mathbb{RP}^2$ içinde $z = 0$ doğrusunun tümleyenini ayırır mı? $\mathbb{RP}^2$'yi ayırır mı?
3. $[3 : 4 : 1]$ noktası $x^2 + y^2 = z^2$ koniğinin içinde mi, dışında mı? $[1 : 0 : 0]$ noktası?
:::
