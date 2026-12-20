---
title: Diferansiyel formlar
source: content/G4-manifolds/08-forms-on-manifolds/index.md
source_hash: "93a4db64"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir $1$-form, bir fonksiyonun $df$ diferansiyelinin yaptığı gibi, her noktada bir teğet vektörü ölçer. Bir $2$-form, iki teğet vektörün gerdiği küçük bir yüzey parçasını, onun dönüş yönüyle birlikte ölçer. Bir manifold üzerinde bu tür formlar ne koordinata ne de metriğe ihtiyaç duyar ve her pürüzsüz dönüşüm boyunca geri çekilir. @fig:dfm-opening bir $1$-formu seviye çizgileri yığını olarak, $S^2$'nin alan formunu küçük karelerden oluşan bir alan olarak ve simit üzerindeki bir $2$-formu çizer.

::: figure fig:dfm-opening {fig=g4-dfm-opening width=1.0}
Derecesi $1$ ve $2$ olan formlar. (a) $f(x, y) = x + y^2/4$ fonksiyonunun $df$ $1$-formu, $f = k/2$ seviye çizgilerinin yığını olarak; $p = (0.2, 0.5)$ noktasında $v = (0.9, 0.6)$ vektörüyle birlikte. $(df)_p(v) = 1.05$ değeri, $v$'nin kestiği çizgilerin sayısı olan yaklaşık $2.1$ ile aralarındaki uzaklık olan $1/2$'nin çarpımıdır. (b) $S^2$'nin alan formu, alanları aynı olan küçük teğet karelerden oluşan bir alan olarak; her karede doğudan kuzeye dönen bir yay vardır, bu dış normalin yönüdür. (c) $T^2$ üzerinde $d\theta \wedge d\varphi$ formu; karşılıklı kenarları yapıştırılmış $[0, 2\pi]^2$ karesi üzerinde çizilmiştir: her birinde saat yönünün tersine dönen aynı yay bulunan on altı eşit hücre.
:::

N2, $\mathbb{R}^n$'nin açık kümeleri üzerinde formları ve $d$ dış türevini kurdu, A2 ise bir vektör uzayının dış cebirini kurdu. Bu bölüm ikisini de manifoldlara taşır. $M$ üzerinde bir $k$-form, her teğet uzayda alterne bir $k$-tensörün pürüzsüz bir seçimidir. Pürüzsüz bir dönüşümle geri çekme, kama çarpımı ve $d$ haritalar kullanılmadan tanımlanır ve birbirleriyle yer değiştirir. Bu yüzden N2'nin her formülü $M$ üzerinde de geçerlidir ve $S^2$'nin alan formu, çemberin açı formu, $SO(3)$ ve $\mathbb{R}P^2$ üzerindeki formlar birer örnek olur.

Bölüm 7'deki Lie türevi, bir akışın bir tensör alanını nasıl değiştirdiğini ölçer. Formlar üzerinde Lie türevinin $d$ ve içsel çarpım cinsinden kısa bir ifadesi vardır: Cartan formülü. Onunla dönmelerin kürenin alanını koruduğunu ve bir akışın, ancak ve ancak alanının diverjansı $0$ ise $\mathbb{R}^n$'nin hacmini koruduğunu göstereceğiz.

$d\omega = 0$ olan bir formun başka bir formun $d$'si olması gerekmez. Çemberin açı formu ve kürenin alan formu ilk örneklerdir ve tam olmamaları delikleri ortaya çıkarır. Bölüm 9 ve 10 bunu kesinleştirir. Son iki kısım formların fizikte iş başında olduğunu gösterir. Elektromanyetizmanın dört Maxwell denklemi, uygun birimlerde, uzay ve zaman üzerindeki bir $2$-form $F$ için $dF = 0$ ve $d{\star}F = j$ olur. Mekaniğin Hamilton denklemleri, bir simplektik form $\omega$ için $i_{X_H} \omega = dH$ olur ve sarkaç sürekli kullanılan örnektir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- alterne tensörlerin kama çarpımlarını ve içsel çarpımlarını hesaplamak ve onları kama tabanında açmak;
- bir manifold üzerindeki diferansiyel formları haritalarda yazmak ve bileşenlerini bir haritadan ötekine dönüştürmek;
- formları, stereografik harita ve Hopf dönüşümü gibi pürüzsüz dönüşümler boyunca geri çekmek;
- bir manifold üzerinde dış türevi hesaplamak ve onun değişmez formülünü kullanmak;
- formların Lie türevlerini Cartan formülüyle hesaplamak ve bir akışın bir hacim formunu koruyup korumadığına karar vermek;
- çember, simit ve küre üzerinde kapalı formları tam formlardan ayırmak;
- Maxwell denklemlerini formlarla yazmak, bir potansiyel ve onun ayar serbestliğini bulmak;
- bir simplektik manifold üzerinde bir fonksiyonun Hamilton vektör alanını bulmak ve akışının enerjiyi ve hacmi koruduğunu ispatlamak;
- polinom formların kama çarpımlarını, $d$'sini ve Lie türevlerini bir programla hesaplamak.

## Ön koşullar

Bölüm 1'den stereografik haritalara (@eq:smf-stereographic), simide (@ex:smf-torus), $SO(3)$'e (@thm:smf-so3) ve $\mathbb{R}P^2$'ye (@def:smf-real-projective-space) ihtiyacınız var. Bölüm 2'den kotanjant demete (@def:tgt-cotangent-bundle) ve @eq:tgt-df-coordinates eşitliğine ihtiyacınız var. Bölüm 3'ten Hopf dönüşümüne (@prop:sie-hopf-map) ihtiyacınız var. Bölüm 4'ten tümsek fonksiyonlarına (@def:pou-bump) ihtiyacınız var. Bölüm 5'ten akışlara ve Lie parantezine (@def:vff-flow, @def:vff-lie-bracket) ihtiyacınız var. Bölüm 7'den tensör alanlarına, tensörlerin geri çekmelerine ve Lie türevine (@def:tlie-tensor-field, @eq:tlie-pullback-tensor, @def:tlie-lie-derivative, @thm:tlie-invariance) ihtiyacınız var. A2'den [[alternating-map|alterne dönüşümlere]], [[exterior-power|dış kuvvetlere]] ve [[hodge-star|Hodge yıldızına]] (@def:wedge-alternating, @thm:wedge-basis, @def:wedge-hodge-star) ihtiyacınız var. N2'den açık kümeler üzerinde [[differential-form|diferansiyel formlara]], [[exterior-derivative|dış türeve]] ve [[pullback-form|geri çekmeye]] (@def:k-form, @def:exterior-derivative, @def:pullback-form) ve Poincaré lemmasına (@thm:poincare-lemma-forms) ihtiyacınız var.
