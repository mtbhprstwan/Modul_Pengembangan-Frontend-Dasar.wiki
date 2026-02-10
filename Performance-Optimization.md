## Performance Optimization

Seiring bertambahnya kompleksitas aplikasi React, masalah performa seperti render berulang yang tidak perlu, UI terasa lambat, dan respons interaksi buruk sering muncul. Bab ini membahas bagaimana React melakukan rendering, serta teknik optimasi menggunakan React.memo, useMemo, useCallback, dan performance debugging agar aplikasi tetap cepat, efisien, dan scalable.

Bab ini berfokus pada optimasi rendering, bukan premature optimization.

***

### 1. React Rendering Behavior

React akan melakukan re-render ketika:
* State berubah
* Props berubah
* Parent component re-render

Penting:
* Re-render ≠ DOM update
* React akan membandingkan Virtual DOM sebelum update DOM asli.

Masalah Umum:
* Komponen besar ikut re-render
* Child component re-render padahal props tidak berubah
* Function baru dibuat setiap render

Contoh Masalah
```function Parent() {
  const [count, setCount] = useState(0);

  return (
    <>
      <button onClick={() => setCount(count + 1)}>+</button>
      <Child />
    </>
  );
}
```

Child akan ikut re-render setiap count berubah, meskipun tidak menggunakan count.

***

### 2. React.memo
React.memo adalah Higher Order Component untuk:
* Mencegah re-render komponen
* Jika props tidak berubah

Contoh Penggunaan
```const Child = React.memo(function Child() {
  console.log("Child render");
  return <p>Child Component</p>;
});
```
Dengan React.memo, Child hanya render ulang jika props berubah.

Kapan Menggunakan React.memo

* ✅ Komponen sering re-render
* ✅ Props relatif stabil
* ❌ Komponen kecil & ringan

Catatan Penting
* React.memo hanya shallow comparison
* Function & object props tetap dianggap berubah

***

### 3. useMemo
useMemo digunakan untuk meng-cache hasil perhitungan agar tidak dihitung ulang setiap render.

Masalah Tanpa useMemo
`const expensiveValue = expensiveCalculation(data);`

Contoh useMemo
```
const expensiveValue = useMemo(() => {
  return expensiveCalculation(data);
}, [data]);
```
Use Case useMemo
* Sorting data
* Filtering list besar
* Perhitungan berat
Jangan gunakan untuk semua value kecil (over-optimization).

***

### 4. useCallback
useCallback digunakan untuk meng-cache referensi function, agar tidak dibuat ulang setiap render.

Masalah Umum
`<Child onClick={() => doSomething()} />`

Function baru dibuat setiap render → props berubah → re-render child.

Solusi useCallback
```const handleClick = useCallback(() => {
  doSomething();
}, []);
```
`<Child onClick={handleClick} />`

Hubungan useCallback & React.memo

Kombinasi paling efektif:
* React.memo → mencegah re-render
* useCallback → menjaga props function tetap stabil

***

### 5. Performance Debugging

Optimasi tanpa data = spekulasi.

Tools Debugging

1. React DevTools – Profiler

Digunakan untuk:
* Melihat komponen yang sering render
* Mengukur waktu render
* Menemukan bottleneck

2. Console Logging

`console.log("Component render");`
Sederhana tapi efektif untuk tracing.


3. Why Did You Render (Library)

Mendeteksi render yang tidak perlu.

Strategi Debugging
* Identifikasi komponen lambat
* Cek props & state
* Terapkan memoization
* Uji ulang performa

***

Kesimpulan
* Tidak semua render itu buruk
* Optimasi fokus pada bottleneck nyata
* React.memo → optimasi komponen
* useMemo → optimasi nilai
* useCallback → optimasi function
* Selalu ukur sebelum dan sesudah optimasi

***

## Sumber Referensi

React – Optimizing Performance
https://react.dev/reference/react

React.memo Documentation
https://react.dev/reference/react/memo

useMemo Documentation
https://react.dev/reference/react/useMemo

useCallback Documentation
https://react.dev/reference/react/useCallback

React DevTools Profiler
https://react.dev/learn/profile-your-components