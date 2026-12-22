---
title: "Yerel kompakt değişmeli gruplar ve Pontryagin dualitesi"
source: content/N8-fourier-analysis/10-pontryagin-duality/index.md
source_hash: "292a0fd1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu cilt şimdiye kadar dört Fourier dönüşümü kullandı: çember üzerinde, $\mathbb{Z}$ üzerinde, doğru üzerinde ve sonlu $\mathbb{Z}/N\mathbb{Z}$ grubu üzerinde. @fig:pont-opening içindeki resim dört grubu, her birini dalgalarından biriyle gösteriyor. Her dalga, gruptaki bir toplamı karmaşık sayıların bir çarpımına çevirir.

::: figure fig:pont-opening {fig=n8-pont-opening width=0.95}
Dört grubun her biri üzerinde bir dalganın gerçek kısmı. Sol üstte: $\mathbb{R}$ üzerinde $\xi = \frac34$ ile $\cos 2\pi x \xi$. Sağ üstte: çember üzerinde, $-\pi \le \theta \le \pi$ için $\cos 3\theta$. Sol altta: $\mathbb{Z}$ üzerinde $\theta = \frac{\pi}{5}$ ile $\cos n\theta$. Sağ altta: $\mathbb{Z}/8\mathbb{Z}$ üzerinde $k = 3$ ile $\cos \frac{2\pi jk}{8}$.
:::

Bu bölüm dördünü birlikte ele alır. Ortam, her noktasının kompakt bir komşuluğu olan bir topolojiye sahip bir $G$ grubudur ve $dx$'in yerini N6'daki değişmez ölçü alır. $G$'nin dalgaları aynı türden ikinci bir grup, $G$'nin dualini oluşturur; $G$ üzerindeki fonksiyonların dönüşümleri bu dual üzerinde tanımlıdır. Dualite, dualin dualinin yine $G$ olduğunu söyler. Demek ki dört dönüşüm çiftler hâlinde gelir: çember $\mathbb{Z}$ ile, doğru kendisiyle, $\mathbb{Z}/N\mathbb{Z}$ de kendisiyle.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- yerel kompakt değişmeli grupları tanımak ve Haar ölçüleriyle hesap yapmak;
- doğrunun, çemberin, tam sayıların, sonlu grupların ve bunların çarpımlarının karakterlerini bulmak;
- böyle bir grup üzerindeki Fourier dönüşümünü $L^1(G)$'nin Gelfand dönüşümü olarak açıklamak;
- bir fonksiyonun pozitif tanımlı olup olmadığına karar vermek ve Bochner teoremini $\mathbb{R}^n$ üzerinde ispatlamak;
- dual grubun ölçüsünü, ters çevirme formülü ve Plancherel teoremi geçerli olacak biçimde ölçeklemek;
- Pontryagin dualitesini $\mathbb{R}^n$, çember, $\mathbb{Z}$ ve sonlu grupların çarpımları için ispatlamak ve genel olarak ifade etmek.

## Ön koşullar

G1'den topolojik gruplar (@def:spq-topological-group), yerel kompakt uzaylar (@def:tcpt-locally-compact) ve kompakt-açık topoloji (@def:fsp-compact-open) gerekir. N6'dan Riesz teoremi (@thm:rmk-riesz) ve Haar ölçüsü (@def:rmk-haar, @thm:rmk-haar) gerekir. N7'den Banach-Alaoglu teoremi (@thm:wtop-alaoglu) ve Banach cebirleri (@def:gelf-banach-algebra) gerekir.

Bu ciltten ters çevirme ve Plancherel üzerine teoremler (@thm:fser-absolute-convergence, @thm:ltwo-riesz-fischer, @thm:ftr-inversion, @thm:plch-plancherel) ve Herglotz teoremi (@thm:ltwo-herglotz) gerekir. Bölüm 9'dan kullandıklarımızı hatırlatırız.
