---
title: "Bir alt gruptan gruba"
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/01-indr-opening.md
source_hash: "0d27d83e"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$G$'nin bir $H$ alt grubu ile $G$ grubu birbirlerine iki yönde temsil aktarır. $G$'den $H$'ye adım kolaydır: $H$'nin elemanlarının matrislerini tutun ve ötekileri unutun. $H$'den $G$'ye adım ise bir yapı gerektirir; @fig:indr-opening içindeki örnekte her yan küme için bir doğru, boyutu $3$ olan bir uzay vermişti. Bu kısım kolay yönü ele alır. Bölümün geri kalanı öteki yönü ele alır.

Bölüm boyunca $G$ sonlu bir grup, $H$ bir alt gruptur; temsiller $\mathbb{C}$ üzerindedir ve sonlu boyutludur.

## Kısıtlama

::: definition def:indr-restriction (Kısıtlama)
$\rho: G \to \mathrm{GL}(V)$ bir temsil olsun. $H$'nin aynı $V$ uzayı üzerindeki $\operatorname{Res}^G_H \rho = \rho|_H$ temsiline $\rho$'nun $H$'ye kısıtlaması, yani **temsilin kısıtlaması** (restriction of a representation) denir. $\rho$'nun karakteri $\chi$ ise kısıtlanmış temsilin karakteri, kısıtlanmış karakter olan $\operatorname{Res}^G_H \chi = \chi|_H$'dir. $G$ üzerindeki bir $\varphi$ sınıf fonksiyonu için de aynı biçimde $\operatorname{Res}^G_H \varphi = \varphi|_H$'dir.
:::

::: lean def:indr-restriction
:::

A6'nın diliyle $\operatorname{Res}^G_H V$, skalerleri $\mathbb{C}[H]$'ye kısıtlanmış $V$ $\mathbb{C}[G]$-modülüdür; A6 bu modülü $\operatorname{Res} V$ diye yazar. Hangi gruplar oldukları açıksa $G$ ve $H$'yi gösterimde yazmayız.

Kısıtlama dereceyi korur ve direkt toplamları, dualleri ve tensör çarpımlarını $H$ için aynı işlemlere dönüştürür. Demek ki $\operatorname{Res}$ karakterleri karakterlere gönderir ve sınıf fonksiyonları üzerinde toplamsal ve çarpımsaldır. $K \le H \le G$ ise $\operatorname{Res}^H_K \operatorname{Res}^G_H = \operatorname{Res}^G_K$ olur. $G$'nin bir sınıf fonksiyonunun kısıtlaması $H$'nin bir sınıf fonksiyonudur, çünkü $H$'de eşlenik olan elemanlar $G$'de de eşleniktir. Karşıtı doğru değildir: $H$'nin iki elemanı $G$'de eşlenik olup $H$'de eşlenik olmayabilir. Örneğin $(1\ 2\ 3)$ ve $(1\ 3\ 2)$ $3$-devirleri, Kısım 5.5'in gösterdiği gibi, $S_4$'te eşleniktir ama $A_4$'te eşlenik değildir.

## Önce indirgenemez, sonra indirgenebilir

Bir indirgenemez temsilin kısıtlaması indirgenebilir olabilir. $V$ üçgenin düzlemi olsun; $S_3$'ün $1$, $(1\ 2)$ ve $(1\ 2\ 3)$ elemanlarının sınıfları üzerindeki karakteri $\chi = 2, 0, -1$'dir. $\langle \chi, \chi \rangle = \frac{1}{6}(4 + 0 + 2) = 1$ olduğundan @thm:chor-irreducibility gereğince indirgenemezdir.

$V$'yi, $r = (1\ 2\ 3)$ olmak üzere $C_3 = \langle r \rangle$'ye kısıtlayın. $\omega = e^{2\pi i/3}$ olmak üzere $r$ dönmesinin özdeğerleri $\omega$ ve $\omega^2$'dir. $\lambda$, $C_3$'ün $\lambda(r) = \omega$ olan doğrusal karakteri olsun. O zaman $\operatorname{Res}\chi$'nin $1, r, r^2$'deki değerleri $2, -1, -1$'dir; $\omega + \omega^2 = -1$ olduğundan bunlar $\lambda + \bar\lambda$'nın değerleridir. Demek ki $\operatorname{Res}^{S_3}_{C_3} V$ iki doğrunun, $r$'nin özvektör doğrularının, toplamıdır.

$V$'yi bunun yerine $C_2 = \langle (1\ 2) \rangle$'ye kısıtlayın. $(1\ 2)$ yansımasının özdeğerleri $1$ ve $-1$'dir. Demek ki $\operatorname{Res}\chi = 1 + \varepsilon$ olur; burada $\varepsilon$, $C_2$'nin aşikâr olmayan karakteridir.

Her iki durumda da $\chi$'nin $2$ olan derecesi, derecesi $1$ olan karakterler arasında bölüşülür. Değişmeli bir grubun indirgenemez karakterlerinin hepsinin derecesi $1$'dir (@thm:rgal-abelian-degree-one), bu yüzden herhangi bir temsilin değişmeli bir alt gruba kısıtlaması doğruların toplamıdır. Kısım 5.5 bunu tersine çevirir: bir alt gruba kısıtlamalar, $G$'nin indirgenemez karakterlerinin derecelerini sınırlar.

## İki grup üzerinde iç çarpımlar

Artık iki grubun sınıf fonksiyonlarının iç çarpımları vardır. Grubu alt indis olarak yazarız: ikisi de @def:chor-inner-product tanımındaki gibi olmak üzere, $G$ üzerindeki sınıf fonksiyonları için $\langle \varphi, \psi \rangle_G$, $H$ üzerindeki sınıf fonksiyonları için $\langle \varphi, \psi \rangle_H$. $H$'nin indirgenemez bir $\psi$ karakterinin $\operatorname{Res}\chi$'deki katlılığı, @cor:chor-multiplicity gereğince $\langle \operatorname{Res}\chi, \psi \rangle_H$'dir. Örnekte $\langle \operatorname{Res}\chi, \lambda \rangle_{C_3} = \frac{1}{3}(2 \cdot 1 + (-1)\bar\omega + (-1)\omega) = \frac{1}{3}(2 + 1) = 1$ olur.

Aynı formül bir kısıtlamanın normunu da verir. İndirgenemez bir $\chi$ için şu geçerlidir:
$$ \langle \operatorname{Res}\chi, \operatorname{Res}\chi \rangle_H = \frac{1}{|H|}\sum_{h \in H}|\chi(h)|^2 \le \frac{1}{|H|}\sum_{g \in G}|\chi(g)|^2 = [G : H]. $$
Demek ki indirgenemez bir karakterin indeksi $2$ olan bir alt gruba kısıtlamasının normu $1$ ya da $2$'dir. Bu kısıtlama ya indirgenemezdir ya da farklı iki indirgenemez karakterin toplamıdır. $S_3$'ün düzlemi ve $C_3$ için norm $2$'dir.

::: check chk:indr-opening
1. $S_4$'ün $\chi_3 = 3, 1, -1, 0, -1$ karakterini, $4$ noktasının sabitleyeni olan $S_3$'e kısıtlayın. Sonuç nedir?
2. Doğrusal bir karakterin kısıtlamasının doğrusal bir karakter olduğunu gösterin.
3. $\chi$ indirgenemez ve $[G : H] = 2$ olsun. $\chi$, $H$'nin dışındaki en az bir elemanda $0$'dan farklı ise $\operatorname{Res}\chi$'nin indirgenemez olduğunu gösterin.
:::
