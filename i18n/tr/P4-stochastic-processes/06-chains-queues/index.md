---
title: "Sürekli zamanlı Markov zincirleri ve kuyruklar"
source: content/P4-stochastic-processes/06-chains-queues/index.md
source_hash: "11aafbfd"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bir telefon hattına saatte $40$ çağrı gelir, bir çağrı ortalama $3$ dakika sürer ve çağrıları üç temsilci yanıtlar. Her temsilci zamanın üçte ikisinde meşguldür. Bir arayan, bütün temsilcilerin meşgul olduğunu ne sıklıkta duyar? Arayanların sayısı (@fig:ctq-opening) sürekli zamanlı bir Markov zinciridir ve durağan dağılımı $\frac49$ cevabını verir.

::: figure fig:ctq-opening {fig=p4-ctq-opening width=1.0}
saatte $\lambda = 40$ ve $\mu = 20$ ile, on saatlik simüle edilmiş bir gün boyunca bekleyen ya da hizmet alan arayanların sayısı; numpy tohumu $6$'dır. $3$'teki kesikli çizginin yukarısında bütün temsilciler meşguldür ve arayanlar bekler.
:::

P3 böyle zincirleri sonlu durum kümeleri için, bir sıçrama zincirinden ve üstel saatlerden kurdu. Bu bölüm sayılabilir kümeler üzerinde çalışır. O zaman yeni bir etki ortaya çıkar: zincir sonlu bir sürede sonsuz sayıda sıçrama yapabilir. İkinci yarı, teoriyi birçok sunuculu kuyruklara ve kuyruk ağlarına uygular.

Bu bölümün bütün verileri simüle edilmiştir.

## Hedefler

Bu bölümün sonunda şunları yapabileceksiniz:

- sayılabilir bir küme üzerinde bir zinciri hızlarından kurmak ve patlayıp patlayamayacağına karar vermek;
- bir zincirin geri ve ileri denklemini yazmak ve bunların ne zaman yalnız bir çözümü olduğunu söylemek;
- geçiş olasılıklarını tekdüzeleştirmeyle hesaplamak;
- bir zincirin durağan dağılımını, ortalama dönüş zamanlarını ve uzun vadeli davranışını bulmak;
- bir çağrı merkezinin kaç temsilciye ihtiyaç duyduğunu Erlang formülüyle hesaplamak;
- durağan bir zinciri zamanda ters çevirmek ve bunu bir kuyruğun ayrılışları ve ağlar için kullanmak.

## Ön koşullar

P3, Bölüm 12'den [[q-matrix|Q-matrisi]], [[jump-chain|sıçrama zinciri]] ve [[holding-time|kalma süreleri]], [[poisson-process|Poisson süreci]] ve [[mm1-queue|M/M/1 kuyruğu]] gerekir. P1'den [[exponential-distribution|üstel dağılım]] ve onun belleksizliği gerekir. Bu kitabın Bölüm 2'sinden [[positive-recurrent-state|pozitif kalıcılık]], gezinti ölçüsü ve ayrık zamanlı zincirler için yakınsama teoremi gerekir. İki alıştırma, negatif olmayan [[supermartingale|üst martingallerin]] yakınsadığını kullanır (P3, Bölüm 11).
