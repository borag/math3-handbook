---
title: "Delta yöntemi ve Wilks teoremi"
source: content/P7-mathematical-statistics/06-delta-method/index.md
source_hash: "607cff8d"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Tek bir $2 \times 2$ tablonun, limit dağılımı aynı olan üç test istatistiği vardır (@fig:dlth-three-tests). Bu bölüm bunun nedenini açıklar. Kestirimlerin fonksiyonlarının, kantillerin, rankların ve olabilirlik oranlarının limit dağılımlarını bulur.

::: figure fig:dlth-three-tests {fig=p7-dlth-three-tests width=0.85}
Bahis oranlarının oranının logaritmasının her $\beta$ değeri için tablonun en büyük log-olabilirliği eksi $\hat\beta = 1.504$'teki değeri. Kesikli doğru $\beta = 0$'daki teğettir. Olabilirlik oranı testi $2.567$'lik düşüşü, Wald testi $1.504$'lük yatay uzaklığı, skor testi ise $3.5$'lik eğimi ölçer.
:::

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir kestirimin pürüzsüz bir fonksiyonunun limit dağılımını, türevin $0$ olduğu yerde de, bulmak;
- kantilleri, $U$-istatistiklerini ve rank istatistiklerini bir toplam artı küçük bir hata olarak yazmak;
- Wilks teoremini ispatlamak ve olabilirlik oranı, Wald ve skor testlerini kullanmak;
- kestirilmiş parametrelerle Pearson istatistiğinin serbestlik derecesini saymak;
- değer aralığının kenarındaki bir parametreyi test etmek;
- $F$ testinin ve bootstrap'ın limitte ne zaman doğru olduğunu ve ne zaman başarısız olduğunu söylemek.

## Ön koşullar

Bölüm 3-5: @def:unbi-u-statistic, @thm:unbi-u-variance, @ex:unbi-u-variance, @prop:unbi-information-rules, @ex:umpt-table, @thm:mzes-asymptotic-normal, @cor:mzes-mle, @eq:mzes-local-lln, @eq:mzes-mle-law, @eq:mzes-segment. P2: @prop:sdist-delta-method, @prop:sdist-quantile-asymptotic, @def:hyt-lrt, @thm:hyt-wilks, @pit:hyt-wilks-boundary, @prop:hyt-pearson-df, @prop:hyt-independence-test, @ex:hyt-horse-fit, @thm:hyt-duality, @thm:nlm-idempotent-chi-squared, @eq:nlm-f, @prop:nlm-large-sample, @prop:perm-rank-sum-moments, @prop:perm-u-pairs, @thm:boot-mean-consistent, @thm:boot-max-fails. P3: @thm:wconv-mapping, @thm:wconv-slutsky, @thm:chf-cramer-wold, @thm:lind-multivariate, @thm:lind-lindeberg-feller. N2: @thm:inverse-function. N6: @thm:lsp-dense.

Bu bölümde $\varphi$ bir dönüşümdür ya da rank skorlarını veren fonksiyondur; $\varphi_0$ ve $\Phi$ ise $N(0, 1)$'in yoğunluğu ve dağılım fonksiyonudur. $\mathbf{1}_k$ matrisi birim matristir. $r$ harfi örneklem korelasyonu, bir çekirdeğin mertebesi ya da koşulların sayısıdır.

Programlar `examples/P7/asymp/` içindedir.
