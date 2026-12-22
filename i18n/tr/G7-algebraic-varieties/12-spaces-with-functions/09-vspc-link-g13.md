---
title: "Bağlantı: şemaların eklediği"
source: content/G7-algebraic-varieties/12-spaces-with-functions/09-vspc-link-g13.md
source_hash: "cfc50a05"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım G13 Şemalar'a devam eden okurlar içindir. İspat içermez ve kitapta başka hiçbir şey ona bağlı değildir.

## Bir varyetenin görmediği üç şey {#sec:vspc-g13-link}

Her $U$ açık kümesine $\mathcal{O}_X(U)$ halkasını veren kural, kısıtlama ve yerel parçalar üzerine koşullarla birlikte, $X$ üzerinde bir fonksiyonlar *demetidir*. F6 Kategori Teorisi demetleri genel olarak tanımlar ve onların elemanları fonksiyon olmak zorunda değildir. G13'ün konusu olan bir *şema*, afin parçalardan yapıştırılmış, bir halkalar demeti taşıyan bir uzaydır. Parçalar, A7'den bildiğimiz topolojiyle (@def:prsp-spectrum), halkaların $\operatorname{Spec} A$ spektrumlarıdır. Bir varyeteden üç farkı vardır.

*Daha çok nokta.* $\operatorname{Spec} A$'nın noktaları $A$'nın bütün asal idealleridir. Bir varyetenin noktaları maksimal olanlardır (@prop:avar-closed-points). O zaman bir yüzey içindeki bir eğri, yüzeyin bir noktasıdır da ve indirgenemez bir varyetenin, kapanışı varyetenin tamamı olan yalnız bir noktası vardır.

*Daha çok fonksiyon.* $A$ halkasının nilpotent elemanları olabilir. $\operatorname{char} k \ne 2$ olsun ve $\varphi : \mathbb{A}^1 \to \mathbb{A}^1$, $x \mapsto x^2$ dönüşümünü alın. $a$ üzerindeki lifinin denklemi $x^2 = a$'dır ve onun için doğal halka, $k$ üzerinde boyutu $2$ olan $k[x]/(x^2 - a)$'dır. $a \ne 0$ için bu, iki noktanın $k \times k$ halkasıdır. $a = 0$ için $k[x]/(x^2)$'dir. Bir varyete olarak $0$ üzerindeki lif, halkası $k$ olan yalnız bir noktadır ve $2$ sayısı kaybolur. Bir şema olarak, halkası $k[x]/(x^2)$ olan yalnız bir noktadır, katlılığı $2$ olan bir nokta (@fig:vspc-scheme). Onun üzerindeki $x$ fonksiyonunun biricik noktadaki değeri $0$'dır, ama kendisi $0$ değildir. Demek ki bir fonksiyon artık değerleriyle belirlenmez.

*Daha çok taban halkası.* $k[X]$'in yerinde herhangi bir değişmeli halkaya izin verilir. $\operatorname{Spec} \mathbb{Z}$ uzayının her asal sayı için bir noktası ve $0$ ideali için tek bir noktası vardır ve bir $n$ sayısı, onun üzerinde, $p$'deki değeri $n \bmod p$ olan bir fonksiyondur. $y^2 = x^3 - x$ denklemi $\operatorname{Spec} \mathbb{Z}$ üzerinde bir uzay verir; bunun $p$ noktaları üzerindeki kısımları $p$ modülündeki eğrilerdir.

::: figure fig:vspc-scheme {fig=g7-vspc-scheme width=0.95}
$a = x^2$ parabolü ve lifleri. $a \ne 0$ üzerinde iki nokta vardır. $a = 0$ üzerinde bir varyete, halkası $k$ olan yalnız bir nokta, bir şema ise halkası boyutu $2$ olan $k[x]/(x^2)$ olan yalnız bir nokta görür. Ok, $x^2 = 0$ olan $x$ fonksiyonunu temsil eder.
:::

Yöntem kalır. Bir şema @thm:vspc-gluing teoremindeki gibi yapıştırılır, afin bir şemaya bir dönüşüm @prop:vspc-to-affine önermesindeki gibi halkaların bir homomorfizmasıdır ve ayrılmış şemaların köşegeni kapalıdır.
