---
title: "Frobenius karşılıklılığı"
source: content/A8-representations-of-finite-groups/05-induction-reciprocity/03-indr-reciprocity.md
source_hash: "07cee6e9"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Kısım 5.2'nin $\operatorname{Ind}_{C_2}^{S_3}\varepsilon = \operatorname{sgn} + \chi$ indüklenmiş karakteri indirgenebilirdir, $\operatorname{Ind}_{C_3}^{S_3}\lambda = \chi$ ise indirgenemezdir. Tek bir özdeşlik ikisini de öngörür: indüklenmiş bir karakterin $G$'nin karakterleriyle iç çarpımları, $H$ üzerinde iç çarpımlardır.

## Karşılıklılık formülü

::: theorem thm:indr-frobenius-reciprocity (Frobenius karşılıklılığı)
$\psi$, $H$ üzerinde, $\varphi$ ise $G$ üzerinde bir sınıf fonksiyonu olsun. O zaman
$$ \langle \operatorname{Ind}_H^G\psi, \varphi \rangle_G = \langle \psi, \operatorname{Res}^G_H\varphi \rangle_H. $$
:::

::: lean thm:indr-frobenius-reciprocity
:::

Bu özdeşliğe **Frobenius karşılıklılığı** (Frobenius reciprocity) deriz. $\operatorname{Ind}$ ile $\operatorname{Res}$'in, sınıf fonksiyonlarının iç çarpımlarına göre birbirinin eşlenik operatörü olduğunu söyler.

::: proof
$\operatorname{Ind}$'in tanımı gereğince
$$ \langle \operatorname{Ind}\psi, \varphi \rangle_G = \frac{1}{|G|\,|H|}\sum_{x \in G}\sum_{g \in G}\psi^{\circ}(x^{-1}gx)\overline{\varphi(g)}. $$
$y = x^{-1}gx$ koyun. $\varphi$ bir sınıf fonksiyonu olduğundan $\varphi(g) = \varphi(y)$ olur. Sabit her $x$ için $g \mapsto y$ dönüşümü $G$'den $G$'ye birebir örtendir. Demek ki iç toplam, $x$'in $|G|$ değerinin her biri için $\sum_{y \in G}\psi^{\circ}(y)\overline{\varphi(y)}$'dir ve
$$ \langle \operatorname{Ind}\psi, \varphi \rangle_G = \frac{1}{|H|}\sum_{y \in G}\psi^{\circ}(y)\overline{\varphi(y)} = \frac{1}{|H|}\sum_{h \in H}\psi(h)\overline{\varphi(h)} = \langle \psi, \operatorname{Res}\varphi \rangle_H. $$
Ortadaki adım, $\psi^{\circ}$'in $H$'nin dışında $0$ olmasını kullanır.
:::

İkinci bir ispat modüllerden gelir. $\psi$, $H$'nin bir $W$ temsilinin, $\chi$ de $G$'nin bir $V$ temsilinin karakteri olsun. @prop:chor-hom-dim ve A6, @prop:hadj-frobenius-reciprocity gereğince
$$ \langle \operatorname{Ind}\psi, \chi \rangle_G = \dim \operatorname{Hom}_G(\operatorname{Ind}W, V) = \dim \operatorname{Hom}_H(W, \operatorname{Res}V) = \langle \psi, \operatorname{Res}\chi \rangle_H. $$
Teoremin iki tarafı da $\psi$'de doğrusal, $\varphi$'de eşlenik doğrusaldır. Karakterler $H$'nin ve $G$'nin sınıf fonksiyonlarını gerer (@thm:chor-basis), bu yüzden karakterler durumu teoremi verir. Birinci ispat yalnızca formülü kullanır; ikincisi ise formülün nereden geldiğini gösterir: dönüşüm uzaylarının bir izomorfizmasından.

## Formülü bir tablo olarak okuma

$\chi \in \operatorname{Irr}(G)$ ve $\psi \in \operatorname{Irr}(H)$ olsun ve $m(\chi, \psi) = \langle \operatorname{Ind}\psi, \chi \rangle_G$ koyun. @cor:chor-multiplicity gereğince $m(\chi, \psi)$, $\chi$'nin $\operatorname{Ind}\psi$'deki katlılığıdır. Teorem gereğince aynı zamanda $\psi$'nin $\operatorname{Res}\chi$'deki katlılığıdır. Demek ki tam sayılardan oluşan tek bir tablo her iki ayrışımı da verir:
$$ \operatorname{Res}\chi = \sum_{\psi \in \operatorname{Irr}(H)} m(\chi, \psi)\,\psi, \qquad \operatorname{Ind}\psi = \sum_{\chi \in \operatorname{Irr}(G)} m(\chi, \psi)\,\chi. $$

$S_3$ içindeki $C_3$ için kısıtlamalar $\operatorname{Res}1 = 1$, $\operatorname{Res}\operatorname{sgn} = 1$ ve $\operatorname{Res}\chi = \lambda + \bar\lambda$'dır (Kısım 5.1). @fig:indr-reciprocity, $m(\chi, \psi)$ sayılarını $\operatorname{Irr}(S_3)$ ile $\operatorname{Irr}(C_3)$ arasındaki ayrıtlar olarak çizer. Yukarıdan okununca ayrıtlar kısıtlamaları verir. Aşağıdan okununca, başka hesap gerekmeden, indüklenmiş karakterleri verir:
$$ \operatorname{Ind}1 = 1 + \operatorname{sgn}, \qquad \operatorname{Ind}\lambda = \chi, \qquad \operatorname{Ind}\bar\lambda = \chi. $$
Dereceler uyuşur: $\operatorname{Ind}\psi(1) = 2\psi(1)$ her durumda $2$'dir.

::: figure fig:indr-reciprocity {fig=a8-indr-reciprocity width=0.9}
$S_3$'ün (üstte) ve $C_3$'ün (altta) indirgenemez karakterleri. $m(\chi, \psi) = \langle \operatorname{Res}\chi, \psi \rangle = \langle \chi, \operatorname{Ind}\psi \rangle$, $0$'dan farklı olduğunda bir ayrıt $\chi$ ile $\psi$'yi birleştirir; burada böyle her sayı $1$'dir. $S_3$'ün bir karakterinin altındaki ayrıtlar onun kısıtlamasını verir. $C_3$'ün bir karakterinin üstündeki ayrıtlar ondan indüklenmiş karakteri verir.
:::

::: corollary cor:indr-constituent (İndüklenmiş karakterlerin bileşenleri) {lean="none: Mathlib has induced representations but not the formula for their characters, and the proof is left to a later pass"}
$\chi \in \operatorname{Irr}(G)$ olsun.

1. $m(\chi, \psi) \ne 0$ olan bir $\psi \in \operatorname{Irr}(H)$ vardır. Böyle her $\psi$, $\operatorname{Res}\chi$'nin bir indirgenemez bileşenidir; o zaman $\chi$ de $\operatorname{Ind}\psi$'nin bir indirgenemez bileşenidir.
2. $\chi$, $\operatorname{Ind}\psi$'nin bir indirgenemez bileşeni ise $\chi(1) \le [G : H]\psi(1)$ olur.
3. Her $\psi \in \operatorname{Irr}(H)$ için $\sum_{\chi} m(\chi, \psi)\chi(1) = [G : H]\psi(1)$ olur.
:::

::: proof
$\operatorname{Res}\chi$ karakterinin derecesi $\chi(1) \ge 1$'dir, bu yüzden bir $\psi$ indirgenemez bileşeni vardır ve $m(\chi, \psi) \ne 0$ olur. O zaman teorem gereğince $\chi$, $\operatorname{Ind}\psi$'nin bir indirgenemez bileşenidir. Bu, madde 1'dir. Madde 2 için $\chi(1) \le \operatorname{Ind}\psi(1) = [G : H]\psi(1)$ olur. Madde 3, $\operatorname{Ind}\psi = \sum_\chi m(\chi, \psi)\chi$'nin derecesidir.
:::

Demek ki $G$'nin her indirgenemez karakteri, $H$'nin bir indirgenemez karakterinden indüklenmiş bir karakterde geçer. Kısım 5.5 bunu tablolar kurmak için kullanır.

## Bir çarpımı indükleme

::: proposition prop:indr-push-pull (Bir çarpımı indükleme)
$\psi$, $H$ üzerinde, $\varphi$ ise $G$ üzerinde bir sınıf fonksiyonu olsun. O zaman
$$ \operatorname{Ind}_H^G(\psi \cdot \operatorname{Res}^G_H\varphi) = (\operatorname{Ind}_H^G\psi) \cdot \varphi. $$
Özel olarak $\operatorname{Ind}\operatorname{Res}\varphi = \varphi \cdot \operatorname{Ind}_H^G 1$ olur.
:::

::: proof
$x, g \in G$ için $x^{-1}gx \in H$ ise $\varphi(x^{-1}gx) = \varphi(g)$ olur. Demek ki bütün $x$ için $(\psi \cdot \operatorname{Res}\varphi)^{\circ}(x^{-1}gx) = \psi^{\circ}(x^{-1}gx)\varphi(g)$'dir; bu, $x^{-1}gx \notin H$ iken de geçerlidir, çünkü o zaman iki taraf da $0$'dır. $x$ üzerinden toplayın ve $|H|$'ye bölün. İkinci iddia $\psi = 1$ durumudur.
:::

::: lean prop:indr-push-pull
:::

Modül biçimi $\operatorname{Ind}(W \otimes \operatorname{Res}V) \cong \operatorname{Ind}W \otimes V$'dir (@exr:indr-push-pull-modules). Örneğin $S_3$'te $H = C_2 = \{1, (1\ 2)\}$ olsun; böylece $\operatorname{Ind}1 = 3, 1, 0$ olur. O zaman
$$ \operatorname{Ind}\operatorname{Res}\chi = \chi \cdot \operatorname{Ind}1 = (2, 0, -1) \cdot (3, 1, 0) = 6, 0, 0, $$
bu, $1 + \operatorname{sgn} + 2\chi$ düzenli karakteridir. Bunu $S_3$ ile $C_2$'nin tablosuyla kontrol edebiliriz. $\operatorname{Res}\chi = 1 + \varepsilon$ eşitliğinden karşılıklılık $\operatorname{Ind}1 = 1 + \chi$ ve $\operatorname{Ind}\varepsilon = \operatorname{sgn} + \chi$ verir; toplamları $1 + \operatorname{sgn} + 2\chi$'dir.

Karşılıklılık indüklenmiş bir karakterin normunu da verir: $\langle \operatorname{Ind}\psi, \operatorname{Ind}\psi \rangle_G = \langle \psi, \operatorname{Res}\operatorname{Ind}\psi \rangle_H$. Bunu kullanmak için $\operatorname{Res}\operatorname{Ind}\psi$ gerekir. Bölüm 6 onu $HxH$ çift yan kümeleriyle hesaplar. Bir sonraki kısımda $\psi = 1$'dir ve çift yan kümeler $H$'nin yörüngelerine dönüşür.

::: check chk:indr-reciprocity
1. $\bar\lambda(r) = \omega^2$ olmak üzere $\operatorname{Ind}_{C_3}^{S_3}\bar\lambda$'yı @fig:indr-reciprocity yardımıyla bulun. Sonucu sınıf formülüyle kontrol edin.
2. $\operatorname{Ind}\psi$ indirgenemez ise $\psi$'nin indirgenemez olduğunu gösterin.
3. $G$ değişmeli, $\lambda$ da $H$'nin doğrusal bir karakteri olsun. $G$'nin tam olarak $[G : H]$ doğrusal karakterinin kısıtlamasının $\lambda$ olduğunu gösterin.
:::
