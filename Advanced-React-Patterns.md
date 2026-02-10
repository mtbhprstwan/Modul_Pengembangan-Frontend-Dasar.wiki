## Advanced React Patterns
Seiring bertambahnya skala aplikasi React, tantangan utama bukan lagi syntax, melainkan struktur, reuse logic, dan maintainability. Advanced React 

Patterns adalah sekumpulan pola desain untuk:
* Menghindari duplikasi kode
* Memisahkan logic dan UI
* Membuat komponen lebih fleksibel dan reusable

Bab ini membahas:
* Render Props
* Higher Order Components (HOC)
* Component Composition
* Use Case & Anti-pattern

***

### 1. Render Props

Render Props adalah pola di mana komponen menerima fungsi sebagai props untuk menentukan apa yang akan dirender.

Nama “render” hanyalah konvensi — intinya adalah function as child / prop.

Contoh Render Props

```type MouseProps = {
  render: (position: { x: number; y: number }) => React.ReactNode;
};
function MouseTracker({ render }: MouseProps) {
  const [position, setPosition] = useState({ x: 0, y: 0 });
  return (
    <div onMouseMove={e => setPosition({ x: e.clientX, y: e.clientY })}
      style={{ height: "100vh" }} >
      {render(position)}
    </div>
  );
}
Penggunaan
<MouseTracker
  render={({ x, y }) => (
    <p>
      Mouse position: {x}, {y}
    </p>
  )}
/>
```

Kelebihan
* Logic reuse tanpa inheritance
* UI sangat fleksibel

Kekurangan
* JSX menjadi sulit dibaca
* Bisa menimbulkan wrapper hell

***

### 2. Higher Order Components (HOC)

HOC adalah fungsi yang menerima komponen dan mengembalikan komponen baru dengan tambahan behavior.

const EnhancedComponent = withSomething(BaseComponent);

Contoh HOC (Auth Check)
```
function withAuth(Component: React.ComponentType<any>) {
  return function ProtectedComponent(props: any) {
    const isAuth = useAuthStore(state => state.isAuth);

    if (!isAuth) {
      return <p>Unauthorized</p>;
    }
    return <Component {...props} />;
  };
}
```

Penggunaan

`const DashboardWithAuth = withAuth(Dashboard);`

Kelebihan:
* Cocok untuk logic lintas banyak komponen
* Abstraksi kuat

Kekurangan:
* Sulit di-debug
* Props collision
* Kurang eksplisit dibanding Hooks

***

### 3. Component Composition

Component Composition adalah pola menggabungkan komponen kecil untuk membentuk UI kompleks, tanpa inheritance atau HOC.

Ini adalah pola paling direkomendasikan di React modern.

Contoh Composition dengan children
```function Card({ children }: { children: React.ReactNode }) {
  return <div className="card">{children}</div>;
}


function CardHeader({ title }: { title: string }) {
  return <h2>{title}</h2>;
}
function CardBody({ children }: { children: React.ReactNode }) {
  return <div>{children}</div>;
}

Penggunaan
<Card>
  <CardHeader title="Materi React" />
  <CardBody>
    <p>Advanced React Patterns</p>
  </CardBody>
</Card
```
Keunggulan:
* Readable
* Fleksibel
* Mudah dikembangkan
* Selaras dengan Hooks

***

### 4. Use Case & Anti-pattern

Kapan Menggunakan Pola Tertentu

| Kebutuhan            | Pattern         |
|----------------------|-----------------|
| Reuse logic          | Custom Hooks    |
| UI fleksibel         | Composition     |
| Logic lama (legacy)  | HOC             |
| Kontrol render       | Render Props    |

Anti-pattern yang Harus Dihindari:

Overusing HOC
* Nested HOC berlapis-lapis
* Sulit tracing props

Render Props Berlebihan
* JSX terlalu kompleks
* Sulit dibaca tim lain

God Component
* Logic + UI + fetch + state dalam satu file

Premature Abstraction
* Menggunakan pattern berat untuk kasus sederhana

Prinsip utama:
* Jangan pakai advanced pattern kalau composition sederhana sudah cukup.


***

## Studi Kasus: Advanced React Patterns pada EduSmart

Konteks Umum

Aplikasi EduSmart Dashboard memiliki banyak komponen UI dan logic berulang:
* Auth check
* Layout kartu
* Data display fleksibel

***

### Studi Kasus 1: Render Props untuk Data Display

Masalah
* Komponen membutuhkan cara menampilkan data yang berbeda-beda, tetapi logic fetch sama.

Tugas
* Buat komponen DataFetcher dengan Render Props:
* Logic fetch di satu tempat
* UI ditentukan consumer

***

### Studi Kasus 2: HOC untuk Auth Protection (Legacy)

Masalah
* Banyak halaman membutuhkan auth check yang sama.

Tugas

Buat HOC withAuth untuk:
* Melindungi halaman dashboard
* Menampilkan fallback jika tidak login

Catatan
Diskusikan: Apakah ini masih relevan dibanding Hooks?

***

### Studi Kasus 3: Component Composition untuk UI Card
Tugas

Bangun sistem Card:
* Card
* CardHeader
* CardBody
* CardFooter

Tujuan
* UI fleksibel
* Tanpa conditional rendering kompleks

***

### Studi Kasus 4: Analisis Use Case & Anti-pattern

Tugas Analisis

Diberikan kasus:
* Global auth logic
* UI layout berulang
* Fetch data API

Tentukan:
* Pattern yang tepat
* Pattern yang sebaiknya dihindari
* Alasan arsitekturalnya


***

## Sumber Referensi

React Documentation – Reusing Logic
https://react.dev/learn/reusing-logic-with-custom-hooks

Render Props – React Docs (Legacy Concept)
https://reactjs.org/docs/render-props.html

Higher Order Components
https://reactjs.org/docs/higher-order-components.html

Composition vs Inheritance
https://reactjs.org/docs/composition-vs-inheritance.html

Advanced React Patterns – Kent C. Dodds
https://kentcdodds.com/blog/compound-components-with-react-hooks

