---
title: Engelleri aşmanın yolları
source: content/D14-computational-complexity/09-barriers/08-barr-ways-around.md
source_hash: "8f0e955b"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

$\mathrm{P} \neq \mathrm{NP}$ yolunda üç engel durur. Ama bazı alt sınırlar ispatlanmıştır ve bunlardan en az birinin ispatı ne görelileşir ne de cebirselleşir.

## Bir alt sınır ispatlayan bir algoritma

$\mathrm{ACC}^0$, bir $m \geq 2$ sabiti için $\neg$, $\wedge$, $\vee$ ve $\mathrm{MOD}_m$ kapıları olan, polinom büyüklükte ve sabit derinlikte bir devre ailesinin karar verdiği bütün kümelerin sınıfı olsun. $\wedge$, $\vee$ ve $\mathrm{MOD}_m$ kapılarının herhangi sayıda girdisi olabilir. Bir $\mathrm{MOD}_m$ kapısı, ancak ve ancak $m$, değeri $1$ olan girdilerinin sayısını bölüyor ise $1$ verir. Ailenin düzgün olması gerekmez.

::: theorem thm:barr-williams (Williams) {lean="none: stated only; Mathlib has no Boolean circuits"}
$\mathrm{NEXP}$ içinde olup $\mathrm{ACC}^0$ içinde olmayan bir küme vardır.
:::

R. Williams bunu 2014'te yayımladı [@williams2014]. İspat bir algoritmayla başlar. Algoritma, $n$ girdili bir $\mathrm{ACC}^0$ devresinin en az bir yerde $1$ değerini alıp almadığına karar verir ve $2^n$ girdinin hepsini test etmekten daha hızlıdır. Şimdi $\mathrm{NEXP} \subseteq \mathrm{ACC}^0$ olduğunu varsayalım. O zaman $\mathrm{NTIME}(2^n)$ içindeki bir küme için, kabul edilen her girdinin, küçük devreli bir fonksiyonun tablosu olan bir sertifikası olduğu gösterilebilir. Bir makine bu devreyi tahmin eder ve onu denetlemek için hızlı algoritmayı kullanır. Böylece kümeye $o(2^n)$ nondeterministik zamanda karar verir ve bu, nondeterministik zaman için hiyerarşi teoremiyle çelişir.

Bu fikrin küçük bir durumunu gördük. $\mathrm{P} = \mathrm{NP}$ ise $\mathrm{EXP}$'nin küçük devresi olmayan bir kümesi vardır (@cor:ckts-meyer). Orada da hızlı bir algoritma bir alt sınır verir.

Peki engeller? Williams bunları makalede tartışır. Devrelerin de $A$ için kapılar aldığı $\mathrm{NEXP}^A \subseteq \mathrm{ACC}^A$ olan kâhinler, hatta S. Aaronson'a atfettiği, $\mathrm{NEXP}^{\tilde A} \subseteq \mathrm{ACC}^A$ olan kâhinler vardır. Demek ki teorem ne her kâhinle ne de @def:barr-algebrize anlamında geçerlidir. Doğal ispatlar için iddiası daha zayıftır. İspat bir köşegen argümanı kullanır ve doğruluk tablolarının apaçık hiçbir özelliğini kullanmaz, ama Williams, ispatın doğal hâle getirilebilmesini biçimsel olarak dışlamanın zor olduğunu söyler.

@fig:barr-table sonuçları toplar. $\mathrm{PSPACE} \subseteq \mathrm{IP}$ için ispatlar Bölüm 10'dadır: teorem en az bir kâhinle yanlıştır ve cebirselleşir.

::: figure fig:barr-table {fig=d14-barr-table width=0.95}
Beş önerme ve üç test. İlk iki sütundaki “evet” sözcüğü, önermenin her kâhinle doğru kaldığı ya da cebirselleştiği anlamına gelir. Üçüncü sütun ispatın doğal olup olmadığını söyler. Bir çizgi, testin bu önerme için düşünülmediği ya da bu kitabın onu uygulamadığı anlamına gelir. Son satır, üçüncü sütunu dışında, $\mathrm{P} = \mathrm{NP}$ için de geçerlidir. O sütun @thm:barr-razborov-rudich varsayımını gerektirir.
:::

## Bir ispat için üç test

Biri size $\mathrm{P} \neq \mathrm{NP}$ için bir ispat veriyor. Bu testler ispatın ana fikrini anlamayı gerektirmez (@fig:barr-tests).

1. *Kâhin testi.* Bütün makinelere $\mathrm{TQBF}$ kâhinini verin. Sonuç artık yanlıştır, dolayısıyla en az bir satır geçersiz kalmalıdır. Onu bulun. Bu satır, Cook ve Levin'in tablosu gibi, bir adımın sorusundan ve cevabından fazlasını kullanır.
2. *Polinom testi.* Nondeterministik makineler $A = \mathrm{TQBF}$'nin çok doğrusal $\tilde A$ genişletmesine sorabilsin, deterministik olanlar ise yalnızca $A$'ya. @thm:barr-algebrization gereğince sonuç yine yanlıştır. Demek ki bir formülün yerine bir polinom koymaktan başka bir satır geçersiz kalmalıdır.
3. *Tablo testi.* İspat devrelerin büyüklüğünü sınırlıyorsa, kullandığı doğruluk tablosu özelliğini yazın. @def:barr-natural koşullarından hangisi sağlanmaz? Üçü de sağlanıyorsa ispat yanlıştır ya da @thm:barr-razborov-rudich içindeki gibi sözde rastgele hiçbir ailenin olmadığını da gösterir.

::: figure fig:barr-tests {fig=d14-barr-tests width=0.95}
Bir yol olarak üç test. İlk iki testten birinde yoldan ayrılan bir ispatta bir hata vardır. Üçüncü testte ayrılan bir ispatta bir hata vardır ya da ispat, sözde rastgele fonksiyonlar üzerine olan varsayımı çürütür.
:::

$\mathrm{P} = \mathrm{NP}$ için bir ispatın da testleri vardır. @thm:phie-baker-gill-solovay teoreminin $B$ kümesiyle ya da @thm:barr-algebrization, Madde 1'deki ikiliyle sonucu yanlıştır. Üçüncü test uygulanmaz, çünkü böyle bir ispat bir alt sınır değil, bir algoritma verir.

::: example ex:barr-test (Kısa bir ispat için bir test)
“$\mathrm{NP}$ içindeki bir küme bir tahmin gerektirir. Polinom zamanda deterministik bir makine yalnızca polinom sayıda konfigürasyona uğrar, ama $2^{p(n)}$ tahmin vardır. Demek ki bir girdi için doğru tahmini kaçırır ve $\mathrm{P} \neq \mathrm{NP}$ olur.” $\mathrm{TQBF}$ kâhiniyle her cümle önceki kadar doğru görünür, ama sonuç yanlıştır. Geçersiz kalan satır “doğru tahmini kaçırır” satırıdır. Bir makinenin bir tahmin hakkında bilgi edinmek için ona uğraması gerektiğini varsayar. $\mathrm{TQBF}$'ye sorulan bir soru bütün tahminlerden aynı anda söz eder ve belki akıllıca bir algoritma da bunu yapar.
:::

Bütün testleri geçen bir ispat yine de yanlış olabilir. Testler yalnızca bazı hataları bulur, ama onları çabuk bulur.

::: check chk:barr-ways-around
1. Kâhin testi $\mathrm{TQBF}$ yerine @thm:phie-baker-gill-solovay teoreminin $B$ kümesini kullanabilir miydi?
2. Biri $\mathrm{P} \neq \mathrm{NP}$ olduğunu, $2^{2^{n/2}}$ fonksiyondan yalnızca birinin taşıdığı bir özellikle ispatlıyor. Bu hangi engelden kaçınır?
3. İkinci test neden rastgele bir kâhin değil de $\mathrm{TQBF}$ kullanır?
:::
