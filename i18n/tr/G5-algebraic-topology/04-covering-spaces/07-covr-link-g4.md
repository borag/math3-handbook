---
title: "Bağlantı: dönme grubu"
source: content/G5-algebraic-topology/04-covering-spaces/07-covr-link-g4.md
source_hash: "ccc9c658"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

G4, büzülemeyen bir dönme ilmeği bulur; aynı ilmek iki kez gidildiğinde ise büzülebilir. Bu kısım bu olguyu bir örtü uzayı hakkında bir ifade olarak okur. Sonraki bölümler bu kısma bağlı değildir.

## Dönme grubu ve kemer hilesi {#sec:covr-link-belt link=G4}

G4, birim kuaterniyonlardan $\rho(q)(v) = q v \bar{q}$ ile bir $\rho \colon S^3 \to SO(3)$ dönüşümü kurar (@thm:lgp-su2-so3). Bu, çekirdeği $\{ 1, -1 \}$ olan, $SO(3)$ üzerine bir homomorfizmadır ve $S^3 / \{ \pm 1 \} = \mathbb{R}P^3$'ten $SO(3)$ üzerine bir homeomorfizma indükler.

::: proposition prop:covr-so3 (Dönme grubunun temel grubu) {lean="none: the proof needs the cover of the rotation group by the sphere of dimension 3, which Mathlib does not have"}
$\rho$ dönüşümü $2$ yapraklı bir örtü dönüşümüdür, $S^3$, $SO(3)$'ün evrensel örtüsüdür ve $\pi_1(SO(3)) \cong \mathbb{Z}/2$ olur. Aşikâr olmayan sınıf, bir $\mathbf{n}$ ekseni etrafındaki $R(\mathbf{n}, \theta)$, $0 \le \theta \le 2 \pi$ dönmelerinin $\gamma$ ilmeğinin sınıfıdır.
:::

::: proof
$\{ 1, -1 \}$ grubu $S^3$ üzerinde $q \mapsto -q$ ile etki eder ve $\rho(-q) = \rho(q)$ olur. @lem:covr-finite-free gereğince bu bir örtü uzayı etkisidir, bu yüzden $S^3 \to S^3 / \{ \pm 1 \}$ bölüm dönüşümü bir örtü dönüşümüdür (@thm:covr-orbit). $SO(3)$ üzerine giden homeomorfizmayla bileşkesi $\rho$'dur. Demek ki $\rho$ iki yapraklı bir örtü dönüşümüdür ve lifleri $\{ q, -q \}$'dur. $S^3$ küresi basit bağlantılıdır, dolayısıyla evrensel örtüdür ve @cor:covr-rpn gereğince $\pi_1(SO(3)) \cong \mathbb{Z}/2$ olur. @thm:lgp-su2-so3 teoreminin 2. maddesi gereğince $\gamma$'nın $1$'den başlayan yükseltmesi $\theta \mapsto \cos \frac{\theta}{2} + \sin \frac{\theta}{2} \, \mathbf{n}$'dir ve $-1$'de biter. Bu bir ilmek değildir, bu yüzden $\gamma$'nın sınıfı $\rho_*$'ın aşikâr olan görüntüsünde değildir.
:::

G4, $\gamma$ hakkındaki aynı iki olguyu, $\rho$ için @thm:covr-homotopy-lifting teoreminin özel durumu olan bir yükseltme lemmasıyla, elle ispatlar (@prop:lgp-loop). Önerme bunları hemen verir: $[\gamma]$, mertebesi $2$ olan elemandır, bu yüzden $[\gamma] \ne 1$ ve $[\gamma]^2 = 1$ olur.

G4'ün yuvar modeli (@prop:smf-so3-ball), $\gamma^2$'yi büzen homotopiyi gösterir. Bu modelde $\mathbf{n}$ ekseni etrafında $\theta \in [0, \pi]$ açısı kadar dönme, yarıçapı $\pi$ olan kapalı yuvarın $\theta \mathbf{n}$ noktasıdır ve sınır küresinin karşıt noktaları aynı dönmedir. $\gamma$ ilmeği $I$ merkezinden bir çap boyunca $\pi \mathbf{n}$ sınır noktasına gider, karşıt $-\pi \mathbf{n}$ noktasında yeniden ortaya çıkar ve merkeze geri döner. $\gamma^2$ ilmeği sınırı iki kez geçer. @fig:covr-belt homotopiyi, merkezden geçen bir düzlemde gösterir.

::: figure fig:covr-belt {fig=g5-covr-belt width=1.0}
$\gamma^2$ ilmeği $SO(3)$'ün yuvar modelinde büzülür; çizim, merkezden geçen bir düzlemdedir. Sınır çemberinin karşıt noktaları tek bir dönmedir ve sınırın her geçilişi, aynı biçimli bir karşıt nokta çifti olarak çizilmiştir. (a) $\gamma^2$ ilmeği sınırı, üste ve alta yakın olmak üzere iki kez geçer; görülebilsin diye ikinci çift biraz kaydırılmıştır. (b) İkinci çift çemberin çevresinde döner. (c) İkinci çift neredeyse yarım tur dönmüştür ve noktaları, öteki sırayla, ilk çiftin noktalarına yakındır. (d) Çiftler buluştuğunda iki geçiş birbirini götürür ve ilmek yuvarın içinde kalır, orada merkeze büzülür.
:::

Her karede bir geçişin iki noktası karşıt kalır, bu yüzden her kare $SO(3)$ içinde bir ilmektir. $P$ ve $-P$ ilk çiftin noktaları olsun. Yarım turdan sonra ikinci çift $-P$ ve $P$'dedir. O zaman ilmek merkezden $P$'ye gider ve $-P$'de yeniden ortaya çıkar. Yuvarın içine girip $-P$'ye geri döner, $P$'de yeniden ortaya çıkar ve merkeze geri döner. $-P$'den $-P$'ye giden parça yuvarın içindedir ve o noktaya büzülür. Geri kalanı $P$'ye gider, aynı yoldan geri döner ve merkeze büzülür. Tek geçişi olan bir ilmek bu yolla değiştirilemez. Geçiş çiftleri hareket ettiğinde, birleştiğinde ya da ayrıldığında geçişlerin $2$ modülündeki sayısı değişmez ve bu sayı $\mathbb{Z}/2$ içindeki sınıftır.

G4'ün kemer hilesi, bir kemerle yapılan aynı homotopidir (@fig:lgp-belt). Bir kemerin bir ucunu sabitleyin ve öteki ucunu kemerin doğrusu etrafında $4 \pi$ kadar çevirin. Önerme gereğince bu bükülmeyi çözen bir hareket vardır ve $2 \pi$'lik bir bükülmeyi hiçbir hareket çözmez.

::: check chk:covr-link-g4
1. Yuvar modelinde bir dönme ilmeği sınır küresini beş kez geçiyor. $SO(3)$ içinde sıfıra homotop mudur?
2. @thm:lgp-su2-so3 teoreminin 2. maddesini kullanarak $S^3$'ün $R(\mathbf{n}, \pi)$ dönmesinin üzerindeki iki noktasını bulun.
:::
