---
title: "Bağlantı: karmaşık çarpım"
source: content/T2-algebraic-number-theory/08-quadratic-fields/10-qfld-link-t4.md
source_hash: "5bd96d4b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım, eliptik eğriler üzerine cilt olan T4'ün okurları içindir. Sonraki bölümler ona bağlı değildir. T4, Bölüm 10'da, @sec:qfld-forms kısmının indirgenmiş formlarıyla, üst yarı düzlemin noktaları olarak yeniden karşılaşır.

## Eliptik eğriler olarak ideal sınıfları {#sec:qfld-link-curves link=T4}

$d < 0$ bir temel diskriminant olsun. Bir $\mathfrak{a}$ ideali $\mathbb{C}$'de bir kafestir ve $\mathbb{C}/\mathfrak{a}$ bölümü bir tordur. Bu, bir eliptik eğrinin karmaşık noktalarının grubudur. İki kafes ancak ve ancak biri ötekinin bir karmaşık katı ise izomorf eğriler verir. $\lambda \in \mathbb{C}$ ile $\mathfrak{b} = \lambda\mathfrak{a}$ olduğunu varsayın. O zaman $\lambda$, $K$'nin iki elemanının bir oranıdır, dolayısıyla $\lambda \in K^\times$'tir. Demek ki $\mathbb{C}/\mathfrak{a}$ eğrilerinin izomorfizma sınıfları $h(d)$ ideal sınıfıdır.

Bu eğrilerin kendilerine giden dönüşümleri ötekilerinkinden daha çoktur. $\alpha \in \mathcal{O}_K$ için $\alpha\mathfrak{a} \subseteq \mathfrak{a}$'dır, dolayısıyla $\alpha$ ile çarpma $\mathbb{C}/\mathfrak{a}$ üzerinde etki eder. Buna karmaşık çarpım denir. Bir $\mathbb{C}/(\mathbb{Z} + \mathbb{Z}\tau)$ torunun, $\tau$ tam sayı katsayılı bir ikinci derece denklemin kökü olmadıkça, yalnızca tam sayılarla çarpmaları vardır.

Üst yarı düzlemin $\tau$ koordinatında $[a, b, c]$'nin sınıfı $\tau = (-b + \sqrt d)/(2a)$ noktasıdır. Bu, @eq:qfld-root içindeki $\theta$ kökü için $-\theta'$'dür. Demek ki $\mathbb{Z} + \mathbb{Z}\tau$ kafesi, sınıfı $[a, b, c]$'nin sınıfının tersi olan eşlenik ideale aittir. Her sınıf yine bir kez ortaya çıkar. Bir indirgenmiş form, @fig:qfld-shapes içindeki bölgede bir noktadır. O bölge, T4'te $\mathrm{SL}_2(\mathbb{Z})$'nin temel bölgesidir.

## Sınıf sayısının 1 olması neden rasyonel bir değer verir

T4, $\tau$ ve $\tau_1$'de ancak ve ancak $\mathbb{Z} + \mathbb{Z}\tau$ ve $\mathbb{Z} + \mathbb{Z}\tau_1$ kafesleri birbirinin katları ise aynı değeri alan $j(\tau)$ fonksiyonunu inceler. Demek ki $d$ diskriminantı $h(d)$ farklı $j(\tau)$ sayısı verir. Teori, bunların, derecesi $h(d)$, katsayıları tam sayı ve baş katsayısı $1$ olan tek bir polinomun kökleri olduğunu gösterir [@cox2013, Bölüm 3]. $h(d) = 1$ ise bu polinomun derecesi $1$'dir ve $j(\tau)$ bir tam sayıdır. $d = -163$ için $-640\,320^3$'tür. Bu değerden,
$$ e^{\pi\sqrt{163}} = 262537412640768743.99999999999925\dots $$
sayısının bir tam sayıya, yani $640\,320^3 + 744$'e çok yakın olduğu elde edilir. Euler'in kırk asalını da aynı cisim açıklar.

$h(d) > 1$ için $j(\tau)$ sayıları $K$'nin, derecesi $h(d)$ olan bir genişlemesini üretir. $d = -56$ için @eq:qfld-fourteen içindeki polinomun arkasında bu genişleme vardır. Böylece T4 ve sınıf cismi teorisi, @sec:qfld-opening kısmının sorusunu denkliklerin durduğu yerde sürdürür.
