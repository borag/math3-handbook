---
title: Özet
source: content/P7-mathematical-statistics/09-multiple-testing/summary.md
source_hash: "b31ec3ab"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

- Kapalı test, bütün kesişimlerin testlerini, aile bazında hata oranını denetleyerek, tek tek hipotezler için bir kurala dönüştürür (@thm:mltp-closed). Holm kuralı Bonferroni testinin kapanışıdır (@prop:mltp-holm).
- Simes testinin düzeyi bağımsız p-değerleri için $\alpha$'dır (@thm:mltp-simes), başkaları için $\alpha s_m$'ye kadar çıkar (@prop:mltp-simes-worst). Hochberg kuralı bu testin eşitsizliğine ihtiyaç duyar (@prop:mltp-hochberg).
- Yanlış keşif oranı, yanlış sonuçların ortalama payıdır. Bağımsız ve düzgün dağılımlı doğru p-değerleri için Benjamini ve Hochberg kuralının oranı tam olarak $\frac{q m_0}{m}$'dir (@thm:mltp-bh). Pozitif regresyon bağımlılığı altında bu sınırı korur (@thm:mltp-prds). Herhangi bir bağımlılık için $\frac{q}{s_m}$ düzeyi yeterlidir (@thm:mltp-by).
- $\frac{m_0}{m}$'nin bir kestirimi bağımsız p-değerleri için daha çok sonuç verir (@thm:mltp-storey), ama başkaları için güvenli değildir.
- Yerel oran, tek bir sonucun yanlış olma olasılığıdır. Bu orandaki bir kesim, verilen bir marjinal oran için en çok etkiyi bulur (@thm:mltp-local-fdr).
- Bilinmeyen bir yerdeki $\sqrt{2 r \ln m}$ büyüklüğünde tek bir etki $r > 1$ için bulunabilir, $r < 1$ için bulunamaz (@prop:mltp-max-test). Yüksek eleştiri istatistiği daha zayıf birçok etkiyi saptar.
- Basit bir seçim kuralından sonra, $1 - \frac{q R}{m}$ düzeyindeki aralıkların yanlış kapsama oranı en çok $q$'dur (@thm:mltp-fcr).

## Semboller

| Sembol | Anlam | Kısım |
| --- | --- | --- |
| $I_0$, $m_0$ | doğru hipotezlerin kümesi ve sayısı | @sec:mltp-closed |
| $R$ | reddedilen hipotezlerin sayısı | @sec:mltp-closed |
| $V$ | bir kuralın reddettiği doğru hipotezlerin sayısı | @sec:mltp-closed |
| $p_{(k)}$ | $k$'ninci en küçük p-değeri | @sec:mltp-simes |
| $s_m$ | $1 + \frac12 + \cdots + \frac1m$ | @sec:mltp-simes |
| $q$ | bir oranın düzeyi | @sec:mltp-bh |
| $\hat\pi$ | doğru hipotezlerin payının kestirimi | @sec:mltp-storey |
| $\ell(t)$, $Q(z)$ | yerel oran ve kuyruk oranı | @sec:mltp-two-groups |
| $\mathrm{HC}^*$ | yüksek eleştiri istatistiği | @sec:mltp-sparse |
