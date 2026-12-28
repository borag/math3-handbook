---
title: Funktörler için resimler
source: content/F14-monoidal-categories/03-string-diagrams/08-strd-functors.md
source_hash: "ec0cfaeb"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathcal{C} \to \mathcal{C}$ funktörleri, $F \otimes G = F \circ G$ ile katı bir monoidal kategori oluşturur, dolayısıyla onları çizebiliriz. Farklı kategoriler arasındaki funktörleri, örneğin bir eşlenikliğinkileri de çizebilir miyiz?

## Bölgeler

Resmin her bölgesi bir kategori ise evet. İpler arasındaki bir *bölge* bir kategoridir. Bir *ip*, sağındaki kategoriden solundaki kategoriye giden bir funktördür. Bir *kutu* bir doğal dönüşümdür. İplerden oluşan bir $F_1 \, F_2 \cdots F_n$ sözcüğü $F_1 \circ F_2 \circ \dots \circ F_n$ bileşkesi demektir, dolayısıyla en sağdaki kategori kaynaktır. Bir $\mathcal{C}$ bölgesindeki boş sözcük, $1_{\mathcal{C}}$ birim funktörü demektir.

$\theta \colon F \Rightarrow F'$ olmak üzere bir $(U, \theta, V)$ katmanı, bileşenleri $U(\theta_{V(X)})$ olan $U \theta V \colon U F V \Rightarrow U F' V$ doğal dönüşümüdür. Bir diyagram, katmanlarının bileşkesidir. Hamle için $\psi \colon G \Rightarrow G'$, ortada bir $V$ funktörü olmak üzere, $\theta$'nın sağında dursun. O zaman $(F' V \psi) \circ (\theta V G) = (\theta V G') \circ (F V \psi)$ olur, çünkü her ikisi de $\theta$ ile $V \psi$'nin yatay bileşkesidir (@thm:fnt-interchange). Demek ki bir yer değiştirme hamlesi doğal dönüşümü değiştirmez.

$\mathcal{C}$'nin bir $X$ nesnesi, tek morfizmalı kategoriden $\mathcal{C}$'ye giden bir funktördür. Onu resmin sağ ucunda bir ip olarak çizeriz. O zaman bir $X \to X'$ morfizması bu ipin üzerinde bir kutudur.

## Eşleniklikler

$L \colon \mathcal{C} \to \mathcal{D}$ ve $R \colon \mathcal{D} \to \mathcal{C}$ funktörler olsun. Bir $\eta \colon 1_{\mathcal{C}} \Rightarrow R L$ doğal dönüşümünün üstünde ip yoktur, altında iki ip vardır. Onu, aşağıdan $R$ olarak gelen, tepede dönen ve $L$ olarak aşağı inen bir tek bükülmüş ip olarak çizeriz. Yayın içindeki bölge $\mathcal{D}$'dir. Aynı şekilde $\varepsilon \colon L R \Rightarrow 1_{\mathcal{D}}$, içeride $\mathcal{C}$ olmak üzere, $L$ olarak aşağı inen, dönen ve $R$ olarak yukarı çıkan bir iptir. @fig:strd-zigzag her ikisini de gösteriyor.

::: figure fig:strd-zigzag {fig=f14-strd-zigzag width=0.95}
İki zikzak denklemi. Boyalı bölge $\mathcal{D}$ kategorisi, beyaz bölge $\mathcal{C}$'dir. Solda: $L$ ipi $\varepsilon$'da yukarı, $\eta$'da yine aşağı döner ve çekilerek düzleştirilebilir. Sağda: aynısı $R$ için; $\varepsilon$ sağda, $\eta$ soldadır.
:::

::: proposition prop:strd-adjunction (Bir eşleniklik, bükülmüş bir ip çiftidir)
$\mathcal{C}$ ve $\mathcal{D}$ yerel olarak küçük kategoriler, $L \colon \mathcal{C} \to \mathcal{D}$ ve $R \colon \mathcal{D} \to \mathcal{C}$ de funktörler olsun.

1. $\eta \colon 1_{\mathcal{C}} \Rightarrow R L$ ve $\varepsilon \colon L R \Rightarrow 1_{\mathcal{D}}$, şu eşitlikleri sağlayan doğal dönüşümler olsun:
$$ (\varepsilon L) \circ (L \eta) = 1_L , \qquad (R \varepsilon) \circ (\eta R) = 1_R . $$ {#eq:strd-zigzag}
O zaman, $h \colon L(X) \to Y$ için, $\varphi(h) = R(h) \circ \eta_X$ dönüşümleri bir $L \dashv R$ eşlenikliği oluşturur. Ters dönüşüm, $k \colon X \to R(Y)$ için, $\varphi^{-1}(k) = \varepsilon_Y \circ L(k)$'dir.
2. Her $L \dashv R$ eşlenikliği böyle tam olarak bir ikiliden gelir ve bu ikili onun birimi ile kobirimidir.
:::

::: proof
*Madde 1.* Resimde $h$, üstünde $L$ ve $X$ ipleri, altında $Y$ ipi olan bir kutudur. $\varphi(h)$'yi oluşturmak için $L$ ipini $\eta$ ile bükeriz, $\varphi^{-1}(k)$'yi oluşturmak için $R$ ipini $\varepsilon$ ile geri bükeriz. $h$'ye her ikisini de uygularsak $L$ ipinin iki dönüşü olur. Bir hamle $h$'yi $\varepsilon$ dönüşünün altına getirir. O zaman ip @fig:strd-zigzag içindeki soldaki gibidir ve onu çekip düzleştiririz. Formüllerle,
$$ \varepsilon_Y \circ L R(h) \circ L(\eta_X) = h \circ \varepsilon_{L(X)} \circ L(\eta_X) = h . $$
Birinci adım hamledir, yani $\varepsilon$'un doğallığıdır; ikinci adım ise @eq:strd-zigzag içindeki birinci denklemdir. $k \colon X \to R(Y)$ için $k$ kutusu $\eta$ dönüşünün üstüne çıkar ve ikinci denklem hesabı bitirir:
$$ R(\varepsilon_Y) \circ R L(k) \circ \eta_X = R(\varepsilon_Y) \circ \eta_{R(Y)} \circ k = k . $$
Demek ki iki dönüşüm birbirinin tersidir. @eq:adj-natural için $u \colon X' \to X$ ve $k \colon Y \to Y'$ olsun. O zaman
$$ \varphi(k \circ h \circ L(u)) = R(k) \circ R(h) \circ R L(u) \circ \eta_{X'} = R(k) \circ R(h) \circ \eta_X \circ u = R(k) \circ \varphi(h) \circ u , $$
olur; burada $u$ kutusu $\eta$'nın ötesine geçti. Demek ki $\varphi$ bir eşlenikliktir.

*Madde 2.* $\varphi$ bir eşleniklik olsun ve $\eta_X = \varphi(1_{L(X)})$, $\varepsilon_Y = \varphi^{-1}(1_{R(Y)})$ diyelim. $h \colon L(X) \to Y$ için, $h \circ 1_{L(X)}$ bileşkesine uygulanan @eq:adj-natural, $\varphi(h) = R(h) \circ \eta_X$ verir. Aynı şekilde @eq:adj-natural-inverse, $\varphi^{-1}(k) = \varepsilon_Y \circ L(k)$ verir. $u \colon X' \to X$ için $\varphi(L(u))$ morfizması, birinci formül gereğince $R L(u) \circ \eta_{X'}$, @eq:adj-natural gereğince ise $\eta_X \circ u$'dur. Demek ki $\eta$ doğaldır ve $\varphi^{-1}$ ile aynı argüman $\varepsilon$'un doğal olduğunu gösterir. Şimdi $1_{R(Y)} = \varphi(\varepsilon_Y) = R(\varepsilon_Y) \circ \eta_{R(Y)}$ ve $1_{L(X)} = \varphi^{-1}(\eta_X) = \varepsilon_{L(X)} \circ L(\eta_X)$ olur. Bunlar @eq:strd-zigzag denklemleridir. İkili tektir, çünkü madde 1'deki gibi her ikili için $\varphi(1_{L(X)}) = \eta_X$ ve $\varphi^{-1}(1_{R(Y)}) = \varepsilon_Y$ geçerlidir.
:::

Bu, yine @thm:adj-unit-counit teoremidir ve üçgen özdeşlikleri tek bir kuraldır: *bükülmüş bir ip çekilerek düzleştirilebilir.*

::: example ex:strd-nested (İki eşleniklik)
$L \dashv R$ yukarıdaki gibi olsun; $L' \colon \mathcal{D} \to \mathcal{E}$ ve $R' \colon \mathcal{E} \to \mathcal{D}$ de $\eta'$ ve $\varepsilon'$ ile ikinci bir $L' \dashv R'$ eşlenikliği olsun. $L' L \dashv R R'$ eşlenikliğinin birimi, altında $R \, R' \, L' \, L$ ipleri olan bir resim olmalıdır. $\eta'$ yayını $\eta$ yayının içine çizeriz. Bu, $(R \eta' L) \circ \eta$'dır ve dışarıdan içeriye bölgeler $\mathcal{C}$, $\mathcal{D}$ ve $\mathcal{E}$'dir. $\varepsilon' \circ (L' \varepsilon R')$ kobirimi, $\varepsilon'$ yayının içindeki $\varepsilon$ yayıdır. $L' L$'nin zikzağında paralel iki ip birbiri ardına çekilip düzleştirilir (@exr:strd-composite).
:::

## Bir eşlenikliğin monadı

Bir $L \dashv R$ eşlenikliği, $\mathcal{C}$ üzerinde birimi $\eta$ ve çarpımı $\mu = R \varepsilon L$ olan bir $T = R L$ monadı verir (@thm:mnd-from-adjunction). @fig:strd-monad içinde $\mu$ çarpımının üstünde dört ip vardır, $R \, L \, R \, L$, ve $\varepsilon$ ortadaki iki ipi birleştirir.

::: figure fig:strd-monad {fig=f14-strd-monad width=0.95}
Bir eşlenikliğin $T = R L$ monadı. Boyalı bölge $\mathcal{D}$'dir. Soldan sağa: $\eta$ birimi; $\mu = R \varepsilon L$ çarpımı; ve birleşme yasasının, iki dönüşün farklı yüksekliklerde durduğu iki yanı.
:::

Resimler @def:mnd-monad tanımındaki yasaları ispatlar.

- *Birleşme yasası.* $\mu \circ T \mu$ ve $\mu \circ \mu T$'nin her ikisinin de üstünde altı ip ve $\varepsilon$'un iki kopyası vardır; kopyaların biri 2 ve 3 numaralı ipler, öbürü 4 ve 5 numaralı ipler içindir. İki yan arasındaki fark bu iki kopyanın sırasıdır ve bu, bir yer değiştirme hamlesidir.
- *Birim yasaları.* $\mu \circ \eta T$ içinde $R$ ipinin iki dönüşü vardır ve @eq:strd-zigzag içindeki ikinci denklem $1_T$ verir. $\mu \circ T \eta$ içinde bu dönüşler $L$ ipindedir ve birinci denklem $1_T$ verir.

::: check chk:strd-functors
1. $T = R L$ resminde $R$ ile $L$ arasındaki bölge hangi kategoridir ve dışarıdaki hangisidir?
2. $\delta = L \eta R \colon L R \Rightarrow L R L R$ dönüşümünü çizin. $L R$ komonadı hangi yasayı bir yer değiştirme hamlesiyle sağlar?
:::
