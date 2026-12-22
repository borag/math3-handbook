---
title: "Doğrusal zamanla değişmeyen sistemler"
source: content/C6-signal-processing/01-lti-systems/index.md
source_hash: "e826e323"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir algılayıcı her saniye yeni bir sayı verir ve her sayı bir hata taşır. Hataların arkasındaki yavaş değişimi görmek için kaydı yumuşatırsınız. Her sayının yerine kendisinin ve iki komşusunun ortalamasını koyabilirsiniz. Ortadaki değere daha çok güvenen $\frac14, \frac12, \frac14$ ağırlıklarını kullanabilirsiniz. Ya da sürekli güncellenen tek bir $y$ değeri tutup onu her yeni sayıya doğru, aradaki uzaklığın onda biri kadar kaydırabilirsiniz: $y[n] = 0.9\, y[n-1] + 0.1\, x[n]$. @fig:ltis-smoothers içindeki resim sonuçları gösterir. Bu üç yöntemin ortak yanı nedir?

::: figure fig:ltis-smoothers {fig=c6-ltis-smoothers width=1}
Gürültülü bir kaydın iki yüz sayısı ve kaydın üç yumuşatıcının her birinden sonraki hâli. Her paneldeki ince çizgi gürültüsüz sinyaldir; bu, 100 örnekten sonra yinelenen bir kosinüstür. (a) Kayıt. Gürültünün standart sapması $0.4$'tür. (b) Üç komşunun ortalaması. (c) $\frac14, \frac12, \frac14$ ağırlıkları. (d) $y[n] = 0.9\, y[n-1] + 0.1\, x[n]$ özyinelemesi. Gürültünün çoğunu giderir, ama sonucu sinyalden alçaktır ve yaklaşık 8 örnek geç gelir.
:::

Üçü de doğrusaldır ve üçü de her ana aynı biçimde davranır. Bu iki özellik neredeyse her şeyi belirler. Üçünde de tek bir kısa vuruşa verilen yanıt, her girdiye verilen yanıtı belirler. Saf bir ton girer ve aynı ton, daha büyük ya da daha küçük ve biraz geç olarak, çıkar. Demek ki frekansın tek bir fonksiyonu bütün sistemi betimler.

Bölüm ayrıca, gürültülü bir kayıtta bilinen bir biçimin nasıl bulunacağını sorar. Bu iş için en iyi sistem, tersten çalıştırılan biçimin kendisidir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir sistemin doğrusal ve zamanla değişmeyen olup olmadığına karar vermek ve çıktısını, darbe yanıtıyla bir evrişim olarak hesaplamak;
- bir filtrenin kararlı olup olmadığına karar vermek ve sınırlı bir girdi için en büyük çıktısını hesaplamak;
- bir filtrenin frekans yanıtını, desibel cinsinden kazancını ve gecikmesini bulmak;
- bilinen bir sinyali beyaz gürültü içinde en iyi filtreyle bulmak ve bu filtrenin en iyi olduğunu ispatlamak;
- bir direnci ve bir kondansatörü olan bir devrenin yerine bir özyineleme koymak.

## Ön koşullar

[[bounded-operator|Sınırlı operatörler]] (N7), Hölder eşitsizliği (@thm:lsp-holder), Minkowski eşitsizliği (@thm:lsp-minkowski) ve $L^2$'nin tamlığı (@thm:lsp-riesz-fischer) gerekir. N8'den çember için Riesz-Fischer teoremi (@thm:ltwo-riesz-fischer), Fejér teoremi (@thm:fejr-fejer) ve Kısım 1.8 için doğru üzerindeki Fourier dönüşümü (@def:ftr-fourier-transform) gelir. Kısım 1.2 bir Banach limiti kullanır (@thm:hahn-banach-limit-exists). Kısım 1.7 kovaryansı ve bir toplamın varyansını kullanır (@def:covariance, @thm:variance-of-sum).
