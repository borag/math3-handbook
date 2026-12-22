---
title: "Bağlantı: hesaplama"
source: content/F7-type-theory/01-untyped-lambda/08-ulc-computation.md
source_hash: "3f354991"
translator: agent:tr-claude-sonnet-5-5-2026-12
reviewed_by: ""
---

Bu kısım F5 ile buluşur. F5, Bölüm 5'te λ-hesabını bir hesaplama modeli olarak kullanır. Bu kısım, her şeyi hesaplayan bir hesabın neden mantık olarak kullanılamayacağını ve bu yüzden sonraki bölümün neden tipler eklediğini açıklar. Sonraki bölümler bu kısma bağlı değildir.

## Hesaplama {#sec:ulc-link-f5 link=F5}

Sayılar terimlerle kodlanabilir. $f^n x$ ile $n$ tane $f$ içeren $f(f(\cdots(f x)\cdots))$ ifadesini yazalım, böylece $f^0 x = x$ olur. $n$ sayısının Church sayısı $\overline{n} = \lambda f.\lambda x.f^n x$ terimidir ve bir fonksiyonu $n$ kez uygular. Yani $\overline{0} = \lambda f.\lambda x.x$, $\overline{1} = \lambda f.\lambda x.f x$ ve $\overline{2} = \lambda f.\lambda x.f(f x)$. Aritmetik o zaman bir terimler kümesidir. Ardıl $\lambda n.\lambda f.\lambda x.f(n f x)$, $f$'yi $n$'nin uyguladığından bir kez fazla uygular. @sec:ulc-strategies kısmındaki tablonun 19. satırı onun $\overline{1}$'i üç adımda $\overline{2}$'ye götürdüğünü gösterir. $\overline{m}\,\overline{n}$ terimi, “$f$'yi $n$ kez uygula” fonksiyonunu $m$ kez uygular, bu yüzden $\overline{n^m}$'yi hesaplar. 9. satır $\overline{2}\,\overline{2}$ durumudur: normal sıra $\lambda x.\lambda x'.x(x(x(x x')))$ terimine ulaşır. Bu, bağlı adları farklı olan $\overline{4}$'tür.

Bir program döngülere de ihtiyaç duyar ve λ-hesabı bunları kendine uygulamadan elde eder. $W = \lambda x.f(x x)$ olsun. O zaman $Y f \to_\beta W W \to_\beta f(W W)$ ve $f(Y f) \to_\beta f(W W)$ olur, dolayısıyla
$$ Y f =_\beta f(Y f). $$
Yani $Y f$, her $f$ terimi için $f$'nin bir sabit noktasıdır. $Y$ ile bir fonksiyon, bir [[recursive-definition|özyinelemeli tanım]]daki gibi kendini çağırabilir. $f$ bir değişken olduğunda $Y f$ teriminin normal biçimi yoktur (tablonun 16. satırı): normal sıranın ilkinden sonraki her adımı $f$'nin bir kopyasını daha üretir.

Doğal sayılar üzerinde bir kısmi fonksiyon, bir $F$ terimi şu iki şeyi yapıyorsa λ-tanımlanabilirdir: fonksiyonun tanımlı olduğu her $n$ için $\overline{n}$'yi $n$'deki değerin Church sayısına, tanımlı olmadığı her $n$ için ise normal biçimi olmayan bir terime götürür. Church, λ-tanımlanabilir fonksiyonların, bir algoritmayla hesaplanabilen fonksiyonlarla tam olarak aynı olduğunu öne sürdü [@church1936a]. Turing ise bunların kendi makinelerinin hesapladığı fonksiyonlar olduğunu gösterdi [@turing1937]. F5, Bölüm 5'te λ-tanımlanabilir fonksiyonların, Bölüm 1'deki [[computable-function|hesaplanabilir fonksiyon]]lar olduğunu ispatlar.

Bunun bu bölüm için iki sonucu vardır. Birincisi, bazı hesaplanabilir fonksiyonlar kısmi olduğundan bazı terimlerin normal biçimi yoktur. @prop:ulc-omega önermesinde $\Omega$ bunu göstermişti. İkincisi, hiçbir algoritma bir terimin normal biçimi olup olmadığına karar vermez [@church1936a]. Bu yüzden tipsiz terimler üzerinde, sonlanan terimleri ayıran basit bir koşul yoktur.

Mantık için bu ölümcüldür. Church, 1932 tarihli hesabını, formüllerin terim olduğu bir mantık temeli olarak düşünmüştü [@church1932]. $Y f$ gibi sabit noktalar bir formülün kendisi hakkında konuşmasına izin verir. Kleene ve Rosser, Church'ün ve Curry'nin mantık sistemlerinin tutarsız olduğunu ispatladı [@kleenerosser1935]. Geriye kalan, hesabın mantık içermeyen kısmıdır. Bu bölümün konusu odur ve @prop:ulc-unique-normal-form önermesinin 3. maddesi anlamında tutarlıdır.

Çare, her terime bir tip vermek ve $M N$ ifadesine yalnızca $N$'nin tipi $M$'nin tipine uyduğunda izin vermektir. O zaman $x x$ teriminin tipi yoktur, çünkü $x$'in aynı anda bir $A$ tipine ve bir $A \to B$ tipine sahip olması gerekirdi. Sonraki bölüm basit tipli λ-hesabını tanımlar ve her tipli terimin güçlü normalleşen olduğunu ispatlar. Lean bu biçimde tiplidir ve $\lambda x.x x$ terimini reddeder:

```lean
#check fun x => x x
```

```text
D.lean:1:16: error: Function expected at
  x
but this term has type
  ?m.1

Note: Expected a function because this term is being applied to the argument
  x
fun x => ?m.3 : (x : ?m.1) → ?m.4 x
```

Lean, $x$'e `?m.1` adlı bilinmeyen bir tip verir. `x`'in bir argümana uygulandığını, oysa tipinin bir fonksiyon tipi olmadığını bulur ve bir hatayla durur.
