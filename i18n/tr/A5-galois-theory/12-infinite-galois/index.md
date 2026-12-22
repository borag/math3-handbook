---
title: Sonsuz Galois teorisi
source: content/A5-galois-theory/12-infinite-galois/index.md
source_hash: "6d0284cf"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bölüm 5'te her $n$ için bir $\mathbb{F}_{p^n}$ cismi bulundu ve $\mathbb{F}_{p^m} \subseteq \mathbb{F}_{p^n}$ bağıntısı ancak ve ancak $m \mid n$ ise sağlanır. Hepsini bir araya koyarsak $\mathbb{F}_p$ üzerinde sonsuz dereceli bir $\overline{\mathbb{F}}_p$ cismi elde ederiz. Bu cismin her otomorfizması, her $\mathbb{F}_{p^n}$ üzerinde Frobenius'un bir $\operatorname{Fr}^{a_n}$ kuvvetine kısıtlanır. Bir düzey diğerinin içinde kaldığında $a_n \in \mathbb{Z}/n$ üsleri uyuşmak zorundadır.

$n \mid 24$ için bu cisimler @fig:igal-opening içindeki kafesi oluşturur. Otomorfizma grubu, Frobenius'un kuvvetlerinden oluşan $\mathbb{Z}$ değildir. Uyumlu dizilerden oluşan daha büyük bir $\widehat{\mathbb{Z}}$ grubudur ve sayılamaz bir kümedir. Elemanlarından biri her $j$ için $\mathbb{F}_{p^{2^j}}$ üzerinde birim dönüşümdür ve tek sayı olan her $m$ için $\mathbb{F}_{p^m}$ üzerinde Frobenius'tur.

::: figure fig:igal-opening {fig=a5-igal-opening width=0.95}
$\overline{\mathbb{F}}_p$ cisminin 24'ün bölenleri olan $n$ için $\mathbb{F}_{p^n}$ alt cisimleri. Bir cisim sonrakinin içinde asal dereceyle yer aldığında birleştirilmiştir. Her cismin yüksekliği $n$ ile artar. Kısa noktalı çizgiler kafesten $\mathbb{F}_{p^9}$, $\mathbb{F}_{p^{16}}$, $\mathbb{F}_{p^{18}}$, $\mathbb{F}_{p^{36}}$, $\mathbb{F}_{p^{48}}$, $\mathbb{F}_{p^{72}}$ ve $\overline{\mathbb{F}}_p$'nin geri kalanına doğru çıkar. Ayrıtlardaki dereceler 2 ve 3'tür.
:::

Bölüm önce $\overline{\mathbb{F}}_p$ cismini kurar ve otomorfizmalarını bulur. Sonra ters limitleri ve profinit grupları tanımlar; $\widehat{\mathbb{Z}}$ ve $p$-adik tam sayılar $\mathbb{Z}_p$ bunların ilk örnekleridir. Sonlu olsun olmasın her Galois genişlemesinin bir profinit Galois grubu vardır. Bu grup üzerindeki Krull topolojisi, hangi alt grupların cisimlere karşılık geldiğini belirler. Krull'un temel teoremi kapalı alt grupları ara cisimlerle eşler.

$\mathbb{Q}$ üzerindeki iki aile, teoremi iş başında gösterir. $p$ kuvveti mertebeli birim kökler $\mathbb{Z}_p^\times$ grubunu, bütün birim kökler ise $\widehat{\mathbb{Z}}^\times$ grubunu verir. Bütün asalların karekökleri, sayılabilir sonsuz çoklukta $\mathbb{Z}/2$ kopyasının çarpımını verir. Bu grubun indeksi 2 olan sayılamaz çoklukta alt grubu vardır, ama yalnızca sayılabilir çoklukta kuadratik cisim vardır. Son kısım, sayı teorisi kitaplarının incelediği mutlak Galois grubu $G_K$'yi adlandırır.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- $\overline{\mathbb{F}}_p$ cismini sonlu cisimlerin birleşimi olarak kurmak ve $\mathbb{F}_p$ üzerinde her dereceden indirgenemez polinomların sayısını bulmak;
- $\widehat{\mathbb{Z}}$ ve $\mathbb{Z}_p$ içinde uyumlu dizilerle hesap yapmak ve $\widehat{\mathbb{Z}}$ içinde tam sayı olmayan bir eleman bulmak;
- $\operatorname{Gal}(\overline{\mathbb{F}}_p/\mathbb{F}_p)$ grubunu, Frobenius'u topolojik üreteç alarak $\widehat{\mathbb{Z}}$ ile özdeşleştirmek;
- sonsuz bir Galois grubunu sonlu grupların ters limiti olarak yazmak ve bir alt grubun Krull topolojisinde açık ya da kapalı olup olmadığına karar vermek;
- sonsuz Galois genişlemeleri için temel teoremi ifade etmek, bir alt grubun sabit cismini ve bir alt grubun kapanışını bulmak;
- $\operatorname{Gal}(\mathbb{Q}(\zeta_{p^\infty})/\mathbb{Q})$ grubunu $\mathbb{Z}_p^\times$ ve $\operatorname{Gal}(\mathbb{Q}^{\mathrm{ab}}/\mathbb{Q})$ grubunu $\widehat{\mathbb{Z}}^\times$ olarak tanımlamak;
- $\operatorname{Gal}(\mathbb{Q}(\sqrt 2, \sqrt 3, \sqrt 5, \dots)/\mathbb{Q})$ grubunun yalnızca $\mathbb{Q}$'yu sabit bırakan, indeksi 2 olan alt gruplarının neden var olduğunu açıklamak.

## Ön koşullar

Bölüm 5'ten sonlu cisimler, alt cisimleri (@thm:ffld-subfields) ve [[frobenius-automorphism|Frobenius otomorfizması]] (@thm:ffld-galois-cyclic) gerekir. Bölüm 6'dan [[galois-group|Galois grubu]], [[galois-extension|Galois genişlemeleri]] (@thm:ftgt-galois-equiv) ve [[galois-correspondence|temel teorem]] (@thm:ftgt-fundamental) gerekir. Bölüm 7'den [[cyclotomic-field|siklotomik cisimler]] (@thm:cycl-galois-group) ve [[kronecker-weber-theorem|Kronecker-Weber teoremi]] gerekir. Bölüm 2'den izomorfizmaların parçalanma cisimlerine genişletilmesi (@thm:splf-extension) ve parçalanma cisimlerinin tekliği (@thm:splf-uniqueness) gerekir. Bölüm 11'den [[algebraic-closure|cebirsel kapanış]] (@thm:aclo-existence, @thm:aclo-uniqueness) gerekir; yine de @sec:igal-closure-fp kısmı $\overline{\mathbb{F}}_p$ cismini elle kurar. A3'ten $(\mathbb{Z}/p^k)^\times$ grubunun yapısı (@prop:fab-units-structure), A4'ten [[chinese-remainder-theorem|Çin kalan teoremi]] (@cor:rcrt-f1) gerekir. F1'den [[countable-set|sayılabilir]] ve [[uncountable-set|sayılamaz kümeler]] (@thm:cantor-diagonal) gerekir. A2'den [[zorns-lemma|Zorn lemması]] ve bir tabanın varlığı (@thm:fld-basis-exists) gerekir; bunlar @sec:igal-krull kısmındaki bir açıklamada ve @sec:igal-square-roots kısmında kullanılır.
