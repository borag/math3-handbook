---
title: Makine
source: content/F5-computability/02-turing-machines/02-turm-machine.md
source_hash: "edf39ff2"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım, @fig:turm-machine ile gösterilen makineyi bir tanıma dönüştürüyor. Bölüm 1'de yazmaç makineleri için yapıldığı gibi konfigürasyonları ve çalışmaları tanımlıyor, bir makinenin ne zaman bir kısmi fonksiyonu hesapladığını söylüyor. Sonunda makineyi D12'deki makineyle karşılaştırıyor.

## Şeritler, durumlar ve geçişler

::: definition def:turm-machine (Turing makinesi)
Aşağıdakilerle verilen bir $M$ makinesine **Turing makinesi** (Turing machine) denir:

1. sonlu bir $\Gamma$ kümesi, yani şerit alfabesi; bu küme boşluk denen bir $\sqcup$ simgesini içerir;
2. sonlu bir $Q$ durum kümesi ve bir $q_0 \in Q$ başlangıç durumu;
3. $\delta \colon Q \times \Gamma \rightharpoonup \Gamma \times \{ \mathrm{L}, \mathrm{R} \} \times Q$ kısmi fonksiyonu, yani geçiş fonksiyonu.

Girdi alfabesi bir $\Sigma \subseteq \Gamma \setminus \{ \sqcup \}$ kümesidir. Makinenin tam sayılarla numaralanmış hücrelerden oluşan bir şeridi ve bir hücrenin üzerinde duran bir kafası vardır. Her hücre $\Gamma$'dan bir simge tutar. $\delta(q, a) = (b, D, p)$ ise makine $q$ durumunda ve kafanın altında $a$ varken o hücreye $b$ yazar, kafayı bir hücre sola ($D = \mathrm{L}$) ya da sağa ($D = \mathrm{R}$) kaydırır ve $p$ durumuna geçer. $\delta(q, a)$ tanımsızsa makine durur.
:::

::: lean def:turm-machine
:::

$\delta(q, a) = (b, D, p)$ geçişini $q, a \mapsto b, D, p$ satırı olarak yazarız. Bir makinenin tablosu, satırlarının listesidir. Çoğu makinenin hiç satırı olmayan bir $h$ durumu vardır. Kafanın altındaki simge ne olursa olsun $h$'ye girmek makineyi durdurur, bu yüzden $h$ durma durumu olarak işe yarar. $n$ durumlu ve $m$ simgeli bir makinenin en çok $nm$ satırı vardır. Yani bir makine, bir yazmaç programı gibi sonlu bir nesnedir.

Şeridin iki yönde de sonu yoktur ama her an yalnızca sonlu sayıda hücre $\sqcup$ dışında bir simge tutar. Bu, yazmaç makinesinin yazmaçlarındaki sınırsız belleğin karşılığıdır. Burada bellek, sabit sonlu bir kümeden simgelerin durduğu bir hücre sırasıdır. Her biri istenen büyüklükte sayı tutan birkaç hücre değildir.

## Konfigürasyonlar ve çalışmalar

Şerit, sonlu sayıda $i$ dışında her $i$ için $\tau(i) = \sqcup$ olan bir $\tau \colon \mathbb{Z} \to \Gamma$ fonksiyonudur.

::: definition def:turm-configuration (Konfigürasyon, adım, çalışma)
$M$ bir Turing makinesi olsun.

1. Bir $(q, \tau, i)$ üçlüsüne **Turing makinesi konfigürasyonu** (configuration of a Turing machine) denir: $q$ durumu, $\tau$ şeridi ve kafanın altındaki $i$ hücresi.
2. $\delta(q, \tau(i))$ tanımsızsa konfigürasyon bir *durma* konfigürasyonudur. Aksi hâlde, $\delta(q, \tau(i)) = (b, D, p)$ için bir *adım* $(p, \tau', i \pm 1)$ konfigürasyonuna götürür. Burada $\tau'$, $i$ hücresine $b$ yazılmış $\tau$'dur ve işaret $\mathrm{L}$ için $-$, $\mathrm{R}$ için $+$'dır.
3. $M$'nin $\Sigma \cup \{ \sqcup \}$ üzerindeki $w = a_0 a_1 \cdots a_{n - 1}$ kelimesi üzerindeki *çalışması* $(q_0, \tau_w, 0)$ konfigürasyonundan başlar. Burada $0 \le j < n$ için $\tau_w(j) = a_j$ ve başka her yerde $\tau_w(j) = \sqcup$'dur. Çalışma, yapabildiği sürece adım atar. $t$ adım sonraki konfigürasyon bir durma konfigürasyonuysa çalışma $t$ adım sonra durur. Konfigürasyonlarının listesi onun izidir.
:::

::: lean def:turm-configuration
:::

Bir konfigürasyon $u\,q\,v$ kelimesi olarak yazılır. Burada $q$ durumdur ve $v$, şeridin kafadan boş olmayan son hücreye kadar olan içeriğidir. $u$ kelimesi ise boş olmayan ilk hücreden kafanın solundaki hücreye kadar olan içeriktir. Böylece $1011$ girdisindeki başlangıç $q_0\,1011$ olur ve $10\,q\,11$ kafanın üçüncü simgenin üzerinde olduğunu söyler. $v$ kelimesi, o simge boş olsa bile kafanın altındaki simgeyle başlar. Bir konfigürasyon, şeridin kaydırılması farkıyla kelimesiyle belirlenir. Bu kaydırma çalışmada hiçbir şeyi değiştirmez.

Bir yazmaç programının çalışması gibi, bir çalışma da makine ve girdi tarafından belirlenir ve sonsuza kadar sürebilir. Bir konfigürasyona geri dönen makine, @sec:rgm-machines kısmındaki gerekçeyle hiç durmaz. Çalışma, konfigürasyonlar üzerinde bir algoritmadır ve `examples/F5/tm` Go paketi onu uygular.

::: algorithm alg:turm-run (Bir Turing makinesini çalıştırmak)
1. girdi: bir $M$ makinesi, bir $w$ kelimesi ve adım sayısı için bir $N$ sınırı
2. $c \leftarrow (q_0, \tau_w, 0)$, $t \leftarrow 0$
3. $c$ bir durma konfigürasyonu olmadığı sürece: $t = N$ ise durun ve çalışmanın $N$ adım sonra henüz durmadığını bildirin; aksi hâlde $c$ üzerinde bir adım atın ve $t \leftarrow t + 1$ yapın
4. $t$ ve $c$'yi döndürün
:::

Paket şeridi iki yönde de büyüyen bir dilim olarak tutar ve `Step` fonksiyonu bir geçişi yerinde uygular:

```go file=examples/F5/tm/tm.go region=step
a, ok := m.Delta[Key{c.State, c.Tape.Get(c.Head)}]
if !ok {
    return false
}
c.Tape.Set(c.Head, a.Write)
c.Head += int(a.Move)
c.State = a.Next
return true
```

## Toplama yapan bir makine

Add makinesinin girdi alfabesi $\{ 1 \}$, şerit alfabesi $\{ 1, \sqcup \}$'dur. $1^x \sqcup 1^y$ girdisinde, yani arasında bir boşluk olan iki $1$ bloğunda, boşluğu bir $1$ ile doldurur, sona yürür, son $1$'i siler ve geri yürür. Tablosu ve $11 \sqcup 1$ üzerindeki çalışması @fig:turm-trace içindeki resimdedir. Çalışma $x + y + 1$ simgenin üzerinden iki kez geçer ve dönmek için birkaç adım atar, toplamda $2x + 2y + 4$ adım eder. @exr:turm-add-proof alıştırması, sayarak yapılan ispatı ister.

::: figure fig:turm-trace {fig=f5-turm-trace width=1.0}
Add makinesi ve $11 \sqcup 1$ üzerindeki çalışması, yani birli gösterimde $2, 1$ girdisi. Solda tablosunun yedi satırı. Sağda $0, 1, \dots, 10$ adım sonraki $u\,q\,v$ konfigürasyonları. Durum, kafanın altındaki simgenin hemen solunda kalın yazılmıştır. Çalışma $10 = 2 \cdot 2 + 2 \cdot 1 + 4$ adım sonra $h$'de durur ve kafa $111$'in ilk simgesinin üzerindedir.
:::

## Bir fonksiyonu hesaplamak

Bir Turing makinesi kelimeleri okur ve yazar. Sayılar üzerindeki bir fonksiyonu hesaplamak için sayıları kelime olarak yazması gerekir. En basit yol birli gösterimdir: $x$ sayısı, $x$ tane birden oluşan $1^x$ kelimesidir.

::: definition def:turm-computable (Turing hesaplanabilir fonksiyon)
$f \colon \mathbb{N}^k \rightharpoonup \mathbb{N}$ bir kısmi fonksiyon olsun. $1 \in \Sigma$ olan bir Turing makinesi $M$, her $x_1, \dots, x_k$ için $M$'nin $1^{x_1} \sqcup 1^{x_2} \sqcup \cdots \sqcup 1^{x_k}$ kelimesi üzerindeki çalışması

1. ancak ve ancak $f(x_1, \dots, x_k) \downarrow$ ise durursa ve
2. durduğunda şeritte kafadan sağındaki ilk boşluğa kadar $1^{f(x_1, \dots, x_k)}$ varsa ve diğer her hücre boşsa

$f$'yi *hesaplar*. Bir Turing makinesi $f$'yi hesaplıyorsa $f$ fonksiyonuna **Turing hesaplanabilir** (Turing computable) denir. Aynı biçimde $M$, $g \colon \Sigma^* \rightharpoonup \Sigma^*$ kısmi fonksiyonunu, $w$ üzerindeki çalışması ancak ve ancak $g(w) \downarrow$ ise durursa ve durduğunda kafadan ilk boşluğa kadar $g(w)$ varsa ve diğer her hücre boşsa hesaplar.
:::

::: lean def:turm-computable
:::

Böylece Add, $(x, y) \mapsto x + y$ fonksiyonunu hesaplar ve bu fonksiyon Turing hesaplanabilirdir. Diğer her hücrenin boş olması koşulu, bir makinenin cevabının yanında karalama bırakmasını engeller. Bu, makineleri birleştirmeyi kolaylaştırır: $g$'yi hesaplayan bir makine, $f$'yi hesaplayan bir makinenin çıktısı üzerinde başlatılabilir ve ikisi birlikte $g \circ f$'yi hesaplar. Koşulun maliyeti azdır, çünkü bir makine kullandığı hücreleri işaretleyip durmadan önce silebilir. Paket bunu `Output` fonksiyonunda kontrol eder.

Sayılar ikili olarak, $\{ 0, 1 \}$ üzerindeki kelimeler biçiminde de yazılabilir ve @sec:turm-examples bunu yapar. $\mathbb{N}$ üzerindeki bir fonksiyonun hesaplanabilir olup olmadığı bu seçime bağlı değildir: bir makine birliyi ikiliye ve ikiliyi birliye çevirir (@exr:turm-unary-binary). Seçim adım sayısını değiştirir. Bölüm 14'ün ikili gösterimi kullanmasının nedeni budur.

## D12'deki makine

D12 adım saymak için bir Turing makinesi tanımlar (@def:npc-turing-machine) ve bu makine buradakinden üç ayrıntıda farklıdır. Şeridinin $0$ hücresi olan bir sol ucu vardır ve $0$ hücresinde sola hareket kafayı orada tutar. Geçiş fonksiyonu tamdır ve evet ya da hayır cevabını veren $q_{\mathrm{acc}}$ ve $q_{\mathrm{rej}}$ durumlarından birine girerek durur. Kelime kümelerine karar verir, buradaki makine ise fonksiyonları hesaplar. Bu ayrıntıların hiçbiri nelerin hesaplanabileceğini değiştirmez. Kısmi $\delta$'lı bir makine, eksik her ikiliyi bir durma durumuna göndererek tam $\delta$'lı bir makineye dönüşür. Cevaplar şeritte $1$ ve $0$ kelimeleridir. @thm:turm-one-way, her şerit türünün ötekini simüle edebildiğini gösterir.

::: check chk:turm-machine
1. Add makinesinin $1 \sqcup$ üzerindeki, yani $1, 0$ girdisindeki çalışmasının konfigürasyonlarını yazın. Kaç adım sürer ve sayı $2x + 2y + 4$ midir?
2. Bir makinenin tek satırı $q_0, \sqcup \mapsto \sqcup, \mathrm{R}, q_0$'dır. Bu makine boş kelimede ve $1$ kelimesinde ne yapar? Bir argümanlı hangi fonksiyonu hesaplar?
3. Şeridin $-1, \dots, 3$ hücrelerinde $\sqcup 0 1 \sqcup \sqcup$ bulunduğu, kafanın $2$ hücresinde ve durumun $q$ olduğu konfigürasyonu yazın.
:::
