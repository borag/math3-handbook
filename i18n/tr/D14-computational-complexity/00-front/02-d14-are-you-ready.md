---
title: Hazır mısınız?
source: content/D14-computational-complexity/00-front/02-d14-are-you-ready.md
source_hash: "d02e325c"
translator: agent:tr-claude-opus-5-6-2026-12
reviewed_by: ""
---

Bu test, kitabın F5 Hesaplanabilirlik, D12 Algoritmalar, D4 Olasılıksal Yöntem, P1 Olasılık ve A1 Doğrusal Cebir'den kullandığı becerileri denetler. 15 soru içerir. Soruları kalemle ve bilgisayarsız çözün. Çoğu kişi için yaklaşık 60 dakika yeterlidir. Cevaplar kitabın sonunda, @sec:d14-answers kısmındadır ve her cevap, becerinin öğretildiği kısmı belirtir.

12 ya da daha fazla soruyu doğru yaptıysanız Bölüm 1 ile başlayın. Bir soruyu yapamadıysanız, bu kitabın o soruya ihtiyaç duyan bölümüne gelmeden önce cevabında belirtilen kısmı okuyun. 1, 2, 3 ve 6. sorular Bölüm 1 için, 7'den 10'a kadar olan sorular Bölüm 2 için gereklidir. 4 ve 5. sorular Bölüm 4 için gereklidir. 11, 13, 14 ve 15. sorular Bölüm 5 için, 12. soru Bölüm 7 için gereklidir.

## Makineler ve hesaplanabilir kümeler

1. $n$ uzunluğundaki bir kelimenin palindrom olup olmadığına $n$ mertebesinde zamanda karar veren iki şeritli bir makine betimleyin. Tek şeritli bir makine ilk ve son sembolü karşılaştırır, siler ve böyle devam eder. $0^n$ üzerinde yaklaşık kaç adım gerektirir? Birkaç şeridin tek şeritte genel simülasyonu neye mal olur?
2. $K$, $e$ numaralı programın $e$ girdisinde durduğu bütün $e$'lerin kümesi olsun. Hiçbir programın $K$'ye karar vermediğini ispatlayın. $K$ hesaplanabilir sayılabilir midir? Tümleyeni öyle midir?
3. $K$'den, $e$ numaralı programın 0 girdisinde durduğu bütün $e$'lerin $Z$ kümesine bir çok-bir indirgeme verin. Bu, $Z$ hakkında ne söyler? $Z$'den $K$'ye bir indirgeme ne söylerdi?
4. “$e$ numaralı program her girdide durur” ifadesini, karar verilebilir bir bağıntının önündeki niceleyicilerle yazın. Bu, böyle $e$'lerin kümesini hangi $\Sigma_n$ ya da $\Pi_n$ sınıfına yerleştirir? Aynısını “$e$ numaralı program yalnızca sonlu sayıda girdide durur” için yapın.
5. $A$ kâhinli bir program $x$ girdisinde durur. Şu özelliği olan bir $m$ sayısı bulunduğunu gösterin: program, $m$'den küçük bütün sayılarda $A$ ile uyuşan her $B$ kâhiniyle aynı cevabı verir. $A$ kâhiniyle $A$'nın tümleyenine nasıl karar verirsiniz? $A$'nın tümleyeninden $A$'ya her zaman bir çok-bir indirgeme var mıdır?

## Problemler ve indirgemeler

6. Bir $t$ sayısının asal olup olmadığını sınamak için bir program onu $2, 3, \ldots, \lfloor \sqrt{t} \rfloor$ sayılarına böler. $t$, ikili gösterimde $n$ bitle verilmiş olsun. Bölmelerin sayısı $n$'nin bir polinomuyla sınırlı mıdır? $t$ birli gösterimde verilirse cevap neden değişir?
7. “Bu çizgenin bir Hamilton döngüsü vardır” için bir sertifika nedir? Doğrulayıcı neyi, ne kadar zamanda kontrol eder? Bu neden “bu çizgenin Hamilton döngüsü yoktur” için bir sertifika vermez?
8. $(x \vee y \vee z) \wedge (\neg x \vee \neg y \vee z)$ formülünü alın ve 3-SAT'tan bağımsız kümeye indirgemenin kurduğu çizgeyi çizin. Kaç köşesi ve ayrıtı vardır? Bağımsız küme ne kadar büyük olmalıdır? Böyle bir küme ve onun betimlediği atamayı verin.
9. $B$, NP içinde $\text{3-SAT} \le_p B$ olan bir problem olsun. $B$ hakkında ne bilirsiniz? $B$, P içindeyse ne çıkar? Elinizde yalnızca $B \le_p \text{3-SAT}$ varsa ne bilirsiniz?
10. Cook ve Levin teoreminin ispatında bir makine $T$ adım çalışır ve bir formül bu çalışmayı betimler. Formülün bir değişkeni ne söyler? Yaklaşık kaç değişken vardır? Bir satırın üç hücresini sonraki satırın bir hücresiyle karşılaştırmak neden yeterlidir?

## Şans

11. Bir formülün, her birinde üç farklı değişken üzerinde üç literal olan $m$ tümcesi vardır. Bir atamanın en az $\frac78 m$ tümceyi sağladığını gösterin. Böyle bir atamayı parasız nasıl bulursunuz? Hiçbir atamanın 7'den fazla tümcesini sağlamadığı 8 tümceli bir formül verin.
12. $a$ ve $b$ bağımsız hilesiz bitler ve $c = a \oplus b$ bunların 2 modülüne göre toplamı olsun. $a$, $b$, $c$'den herhangi ikisinin bağımsız olduğunu, üçünün ise bağımsız olmadığını gösterin. 10 bağımsız hilesiz bitten bu yolla ikişer ikişer bağımsız kaç hilesiz bit yapabilirsiniz?
13. Bir algoritma her çalıştırmada en az $\frac23$ olasılıkla doğru cevabı verir ve çalıştırmalar bağımsızdır. $k$ tek sayı olmak üzere onu $k$ kez çalıştırır ve çoğunluğu alırsınız. Hoeffding eşitsizliğini kullanarak cevabın en çok $e^{-k/18}$ olasılıkla yanlış olduğunu gösterin. $k = 101$ için bu kaçtır? Hangi $k$ için en çok $2^{-100}$'dür?
14. Bir program ortalama $T$ adım gerektirir. En çok $\frac13$ olasılıkla $3T$ ya da daha fazla adım gerektirdiğini gösterin. Bir test $p$ olasılıkla başarılı olur ve onu başarılı olana kadar tekrarlarsınız. Ortalama kaç test gerekir?

## Özdeğerler

15. $K_4$ tam çizgesinin $A$ komşuluk matrisinin özdeğerlerini bulun. Elemanlarının toplamı 0 olan her $\mathbf{f}$ vektörü için $\lvert \mathbf{f}^{\mathsf T} A \mathbf{f} \rvert \le \lVert \mathbf{f} \rVert^2$ olduğunu gösterin. Verilen bir köşede uzunluğu 3 olan kaç kapalı yürüyüş başlar?
