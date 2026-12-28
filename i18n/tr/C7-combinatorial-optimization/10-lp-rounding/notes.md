---
title: "Notlar"
source: content/C7-combinatorial-optimization/10-lp-rounding/notes.md
source_hash: "4e3d2cf1"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

## Tarihçe

Küme örtüsü için açgözlü algoritma üzerine ilk makaleler 1974 ve 1975'tendir. Johnson birçok problem için hızlı yöntemleri inceledi ve en kötü sonucu optimumla karşılaştırdı [@johnson1974]. Problemlerinden biri tümceler üzerinedir ve yönteminin sabit bir oranı vardır. Lovász açgözlü örtüyü kesirli olanla karşılaştırdı [@lovasz1975b]. Chvátal 1979'da bütün maliyetler için $H_k$ oranını ispatladı [@chvatal1979]. Köşe örtüsü programının yarımları Nemhauser ve Trotter'a aittir [@nemhausertrotter1975]. Hochbaum, küme örtüsü ve köşe örtüsünün yuvarlaması için dual programı kullandı [@hochbaum1982]. Her ayrıta bir kez bakan yöntemi Bar-Yehuda ve Even buldu [@baryehudaeven1981].

Raghavan ve Thompson bir ağdaki yollar için rastgele yuvarlamayı ortaya koydu [@raghavanthompson1987], Raghavan da paranın nasıl kaldırılacağını gösterdi [@raghavan1988]. İki paranın iyisiyle elde edilen $\frac34$ oranı Goemans ve Williamson'a aittir [@goemanswilliamson1994].

Agrawal, Klein ve Ravi, Steiner ormanı için büyüyen hendekleri buldu [@agrawalkleinravi1995]. Goemans ve Williamson bundan genel bir yöntem çıkardı [@goemanswilliamson1995a]. Tesis yerleştirmenin iki evresi Jain ve Vazirani'ye aittir [@jainvazirani2001]. Makinelerdeki işler için köşeler Lenstra, Shmoys ve Tardos'a [@lenstrashmoystardos1990], yinelemeli yuvarlama Jain'e aittir [@jain2001].

## Buradan nereye

Bu ciltte Bölüm 11, doğrusal programın yerine vektörlü bir program koyar ve para yerine rastgele bir düzlemle yuvarlar. Bölüm 12, Kısım 10.6'nın kesimlerini sağ yanı 2 olarak gezgin satıcı problemi için kullanır. D14 cildinde sınırların teorisi vardır. OpenAI'nin Eylül 2026 tarihli iki metni bu konuya aittir ve ikisi de hakem incelemesinden geçmemiş iddialardır. Biri, P ve NP farklıysa köşe örtüsünün 2'nin altında hiçbir oranı olmadığını iddia eder [@openai2026az]. Öbürü, tesis yerleştirmeye yakın olan metrik $k$-ortanca problemi için kesin $1 + \frac2e$ eşiğini iddia eder [@openai2026median].

## Başka kitaplar

[@williamsonshmoys2011] böyle algoritmaların tasarımı üzerine standart kitaptır. Bölüm 1, 4, 5, 7 ve 11'i bu bölümün yöntemlerini ele alır. [@vazirani2001, Bölüm 13-24] bu türden birçok problemi, her birini kendi programıyla ele alır. [@lauravisingh2011] yinelemeli yuvarlama üzerinedir ve onunla birçok kesin teoremi de ispatlar.

Mathlib'de köşe örtüleri `SimpleGraph.IsVertexCover`, harmonik sayılar `harmonic` adıyla vardır [@mathlib2026]. Bulabildiğimiz kadarıyla örtüler için doğrusal programlar ve bu bölümün oranlarından hiçbiri yoktur. @exr:lpro-lean-cover bunlardan birini ispatlar.
