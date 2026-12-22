---
title: "Bağlantı: eliptik eğriler üzerindeki rasyonel noktalar"
source: content/T2-algebraic-number-theory/06-class-group/08-fcls-link-t4.md
source_hash: "5075dc49"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu kısım T4 Eliptik Eğriler'in okurları içindir. Sonraki bölümler ona dayanmaz. T4, Mordell teoremini, mertebesi $2$ olan bir rasyonel noktası bulunan eğriler için tümüyle ispatlar. Genel durumda cebirsel sayı teorisinin iki olgusunu ispatsız kullanır. Bunlardan biri @thm:fcls-finite teoremidir.

## Zayıf Mordell-Weil teoremi {#sec:fcls-link-weak link=T4}

$E$, bir $K$ sayı cismi üzerinde, $e_i \in \mathcal{O}_K$ olmak üzere $y^2 = (x - e_1)(x - e_2)(x - e_3)$ ile verilen bir eliptik eğri olsun. Zayıf Mordell-Weil teoremi, $E(K)/mE(K)$'nin her $m \geq 2$ için sonlu olduğunu söyler (@thm:mord-weil, (a) maddesi). $m = 2$ için ispat, bir $(x, y)$ noktasını $x - e_1$ ve $x - e_2$'nin $K^\times/K^{\times2}$ içindeki sınıflarına gönderir. T4, mertebesi $2$ olan noktalarda uygun bir tanımla, bu dönüşümün $E(K)/2E(K)$ üzerinde birebir olduğunu ifade eder. Değerleri, sonlu bir $S$ kümesinin, yani $2\Delta$'yı bölen asalların dışındaki bütün $\mathfrak{p}$ asalları için $v_{\mathfrak{p}}(\alpha)$'sı çift sayı olan $\alpha$ sayılarının sınıflarıdır. Demek ki geriye bu sınıfların grubunun sonlu olduğunu göstermek kalır.

$S$'yi, sınıfları $\operatorname{Cl}(K)$'yi üreten sonlu sayıda asalla büyütün. Bu, grubu büyütür ve daha büyük grubun sonlu olduğunu göstermek yeter. @prop:fcls-s-integers gereğince $R = \mathcal{O}_{K,S}$ halkası bir esas ideal bölgesidir. $\alpha \in K^\times$'in $S$ dışındaki değerlemeleri çift sayı olsun. O zaman $R$'nin bir $J = \beta R$ kesirli ideali için $\alpha R = J^2$ olur. Demek ki $R$'nin bir $u$ birimi ile $\alpha = u\beta^2$'dir ve $\alpha$ ile $u$'nun sınıfı aynıdır. Demek ki grubumuzun her sınıfı $R^\times/R^{\times2}$'den gelir. Bölüm 7'nin bir teoremi gereğince $R^\times$ grubu sonlu üreteçlidir, dolayısıyla $R^\times/R^{\times2}$ sonludur.

Demek ki sınıf grubunun sonluluğu tek bir cümleyle devreye girer: paydalardaki sonlu sayıda asal bütün idealleri esas yapar. Genel $m$ için ispat, $m$-burulma noktalarının cismi üzerinde aynı biçimdedir [@silverman2009, Kısım VIII.1].
