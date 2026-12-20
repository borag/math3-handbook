---
title: Özet
source: content/S22-statistics/08-sampling-distributions/summary.md
source_hash: "d83f829b"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

1. Parametre, bir evreni anlatan bir sayıdır; $p$, $\mu$ ve $\sigma$ gibi. İstatistik ise bir örneklemden hesaplanan bir sayıdır; $\hat{p}$, $\bar{x}$ ve $s$ gibi. Parametreleri tahmin etmek için istatistikleri kullanırız.
2. Örneklem oranı $\hat{p} = \frac{X}{n}$ sayısıdır; burada $X$, örneklemde özelliği taşıyan üyelerin sayısıdır. Yerine koyarak alınan bir rastgele örneklemde $X$, $n$ ve $p$ parametreli binom dağılımına uyar.
3. Bir istatistiğin örnekleme dağılımı, $n$ büyüklüğündeki bütün olası rastgele örneklemler üzerindeki olasılık dağılımıdır. Çok sayıda örneklemle yapılan bir simülasyon onu bir histogram olarak gösterir.
4. Değerlerinin herhangi bir listesinin olasılığı tek tek olasılıkların çarpımına eşitse rastgele değişkenler bağımsızdır. Bağımsız $X$ ve $Y$ için $E(XY) = E(X)E(Y)$ olur.
5. Bağımsız rastgele değişkenlerin toplamının varyansı, varyanslarının toplamıdır. Standart sapmalar toplanmaz.
6. Binom dağılımına uyan bir değişken için $E(X) = np$ ve $\operatorname{Var}(X) = np(1 - p)$ olur.
7. $E(\hat{p}) = p$ ve $\operatorname{SE}(\hat{p}) = \sqrt{\frac{p(1 - p)}{n}}$ olur. Bir istatistiğin standart hatası, örnekleme dağılımının standart sapmasıdır.
8. $E(\bar{x}) = \mu$ ve $\operatorname{SE}(\bar{x}) = \frac{\sigma}{\sqrt{n}}$ olur. $\sigma$ bilinmiyorsa $\frac{s}{\sqrt{n}}$ kullanırız.
9. Karekök kuralı: örneklemi dört katına çıkarmak standart hatayı yarıya indirir. Evrenin büyüklüğü formüllerde yer almaz.
10. Merkezî limit teoremi: büyük $n$ için $\bar{x}$ değerinin örnekleme dağılımı, evrenin biçimi ne olursa olsun normale yakındır. $\hat{p}$ için pratik kural $np \ge 10$ ve $n(1 - p) \ge 10$ koşuludur.
11. Örnekleme dağılımı normal olduğunda, bütün örneklemlerin %95'inde istatistik ile merkezi arasındaki fark en çok $1.96\operatorname{SE}$ olur.

## Semboller

| Sembol | Anlam | Kısım |
|---|---|---|
| $\hat{p}$ | örneklem oranı, bir örneklemde bir özelliği taşıyanların oranı | @sec:sdi-parameter |
| $\operatorname{SE}(T)$ | bir $T$ istatistiğinin standart hatası, örnekleme dağılımının standart sapması | @sec:sdi-proportion |
