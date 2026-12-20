---
title: "Algoritma nedir: yazmaç makineleri"
source: content/F5-computability/01-register-machines/index.md
source_hash: "be05b7ae"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Öklid'in yöntemi herhangi iki sayının en büyük ortak bölenini bulur ve F2'nin doğruluk tabloları, önerme mantığının herhangi bir formülünün totoloji olup olmadığına karar verir. 1928'de Hilbert, birinci mertebeden mantığın tamamı için aynı türden bir yöntem istedi: bir formül alıp bunun geçerli olup olmadığına sonlu sayıda adımda karar veren bir yöntem. Church ve Turing 1936'da böyle bir yöntemin olmadığını gösterdi. Ama “yöntem yoktur” demek, bütün yöntemler hakkında bir ifadedir ve bunu ispatlamak için bir yöntemin kesin bir tanımı gerekir. Bu tanım nasıl olmalıdır? @fig:rgm-opening bu bölümün cevabını iş başında gösteriyor: sayıları tutan birkaç yazmaçlı bir makine ve $3$ ile $2$ sayılarını toplayan yedi komutluk bir program.

::: figure fig:rgm-opening {fig=f5-rgm-opening width=1.0}
@prop:rgm-add içindeki Add programı ve onun $3, 2$ girdisi üzerindeki çalışması. Her satır bir konfigürasyondur: $t$ adımı, sıradaki komutun $\ell$ numarası ve $R_0$, $R_1$, $R_2$ yazmaçları. Gölgeli bir hücre, son adımın değiştirdiği yazmaçtır. $17$ adım sonra makine halt komutuna ulaşır ve $R_0$ içinde $5 = 3 + 2$ bulunur.
:::

Bu bölüm, cildin ilk hesaplama modelini, yani yazmaç makinesini kurar. Bir program, üç tür komuttan oluşan numaralı bir listedir: bir yazmaca $1$ eklemek, bir yazmaçtan $1$ çıkarmak ya da yazmaç $0$ tutuyorsa atlamak, ve durmak. Bir program bir kısmi fonksiyonu hesaplar; bu, programın sonsuza dek çalıştığı yerlerde tanımsız olabilen bir fonksiyondur. Kopyalama ve başka programları çağırma için makrolarla makine, okuldaki toplamları, çarpımları, bölümleri ve kalanları hesaplar. İkililer, sonlu diziler ve dizgiler için kodlar sayesinde makinenin ihtiyaç duyduğu bütün veriler sayılardır. Bir program bir kümenin gösterge fonksiyonunu hesaplıyorsa bu küme karar verilebilirdir. Son kısım sayma yapar: sayılabilir çoklukta program ve sayılamaz çoklukta fonksiyon vardır, bu yüzden fonksiyonların çoğu hesaplanabilir değildir ve bir köşegen yöntemi bunlardan birini açıkça verir. `examples/F5/regm` Go paketi bölümdeki her programı çalıştırır ve izlerini yazdırır, böylece metindeki her sayıyı kendiniz kontrol edebilirsiniz.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- bir algoritmanın kesin tanımının ne vermesi gerektiğini ve bir problemin algoritması olmadığını ispatlamak için bu tanımın neden gerektiğini açıklamak;
- bir yazmaç programını elle çalıştırmak, konfigürasyonlarını bir iz olarak yazmak ve bir çalışmanın ne zaman durduğunu ya da tekrar ettiğini söylemek;
- bir programın ne zaman bir kısmi fonksiyonu hesapladığını söylemek, toplama, çarpma, kesik çıkarma ve kalanlı bölme için adım sayılarıyla birlikte programlar yazmak;
- goto, clear, copy ve call makrolarını kullanmak ve bunları sade komutlara açmak;
- ikilileri, sonlu dizileri ve dizgileri sayılarla kodlamak, kodları ve parçalarını programlarla hesaplamak;
- karar verilebilir kümelerin tümleyen, birleşim ve kesişim altında kapalı olduğunu ispatlamak;
- programları numaralandırmak ve bazı fonksiyonların hesaplanabilir olmadığını sayarak ve köşegen yöntemiyle ispatlamak.

## Ön koşullar

F1'den fonksiyonları, dizileri ve tümevarımı, sayılabilir kümeleri ve $\pi(m, n) = T(m + n) + n$ eşleme fonksiyonunu (@prop:card-pairing), sayılabilir bir kümenin sonlu dizilerini (@prop:card-finite-sequences) ve Cantor'un köşegen yöntemini (@thm:cantor-diagonal) bilmeniz gerekir. F2'den önerme mantığının doğruluk tablolarını (@alg:plf-truth-table), dizgilerin Gödel numaralarını (@def:inc-godel-number) ve Bölüm 11'in sonundaki “karar verilebilir” ve “listelenebilir” gayriresmî sözcüklerini Church teoremiyle (@cor:inc-church) birlikte bilmeniz gerekir. Bu bölümde F2'den başka hiçbir şey kullanılmaz.
