---
title: Metriklenebilirlik teoremleri
source: content/G1-topology/10-metrization/index.md
source_hash: "d2c7a669"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bir metrik bir topoloji verir: açık kümeler, açık yuvarların birleşimleridir. Bu bölüm ters soruyu sorar. Bir topolojik uzay verildiğinde, yuvarları o uzayın topolojisini veren bir metrik var mıdır? O zaman açık kümeler bir metriğin bütün özelliklerini taşımalıdır. Her noktanın, @fig:metz-opening içindeki resimde olduğu gibi, iç içe yuvarlardan oluşan sayılabilir bir komşuluk tabanı vardır ve ayrık kapalı kümelerin ayrık komşulukları vardır.

::: figure fig:metz-opening {fig=g1-metz-opening width=0.9}
(a) Bir metrik uzayda $B(x, 2^{-n})$ yuvarları $x$ noktasında sayılabilir bir komşuluk tabanı oluşturur ve $x$'i içeren her $U$ açık kümesi bunlardan birini içerir. (b) Sorgenfrey doğrusunun her noktada $[x, x + 2^{-n})$ biçiminde sayılabilir bir tabanı vardır, ama topolojisi hiçbir metrikten gelmez.
:::

Kısım 1, metriklenebilir bir uzayın sahip olması gereken özellikleri sıralar ve bu özellikleri sağlamayan uzayları gösterir. Kısım 2, Urysohn teoremini ispatlar: regüler ve ikinci sayılabilir bir uzay metriklenebilirdir. Kısım 3 çarpımları ele alır. Kısım 4 ve 5, sayılabilir tabanların ötesine geçer. Yerel sonlu aileleri ve parakompakt uzayları tanıtır, A. H. Stone'un metrik uzayların parakompakt olduğunu söyleyen teoremini ispatlar ve metriklenebilir uzayları karakterize eden Nagata-Smirnov teoremini ifade eder.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- metriklenebilir bir uzayın hangi özelliklere sahip olduğunu söylemek ve bu özellikleri bir uzayın metriklenebilir olmadığını göstermek için kullanmak;
- Urysohn metriklenebilirlik teoremini $[0, 1]^{\mathbb{N}}$ küpüne bir gömme yoluyla ispatlamak;
- metrik uzayların sayılabilir bir çarpımı için bir metrik yazmak ve sayılamaz bir çarpımın metriklenebilir olmadığını göstermek;
- parakompakt bir Hausdorff uzayının normal olduğunu ve bir metrik uzayın parakompakt olduğunu ispatlamak;
- Nagata-Smirnov, Bing ve Smirnov metriklenebilirlik teoremlerini ifade etmek ve parakompaktlığın neden gerekli olduğunu göstermek için uzun doğruyu kullanmak.

## Ön koşullar

N3'ten metrik uzayları, metrik uzaylarda kompaktlığı ve Hilbert küpünü bilmeniz gerekir (@thm:cpt-sequential-equivalence, @def:cpt-hilbert-cube). Bölüm 6'dan sayılabilirlik ve ayırma aksiyomlarını bilmeniz gerekir (@def:sax-first-countable, @def:sax-second-countable, @def:sax-regular, @def:sax-normal, @thm:sax-second-countable, @thm:sax-lindelof-normal, @thm:sax-metric-normal). Bölüm 7 ve 9'dan Urysohn lemmasını, bir küpe gömmeyi ve Tychonoff teoremini bilmeniz gerekir (@thm:ury-urysohn, @thm:ury-cube-embedding, @thm:tych-tychonoff).
