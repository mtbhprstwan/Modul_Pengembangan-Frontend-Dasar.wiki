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

`type MouseProps = {`
  `render: (position: { x: number; y: number }) => React.ReactNode;`
`};`
`function MouseTracker({ render }: MouseProps) {`
  `const [position, setPosition] = useState({ x: 0, y: 0 });`
  `return (`
    `<div onMouseMove={e => setPosition({ x: e.clientX, y: e.clientY })}`
      `style={{ height: "100vh" }} >`
      `{render(position)}`
    `</div>`
  `);`
`}`

Penggunaan
<MouseTracker
  render={({ x, y }) => (
    <p>
      Mouse position: {x}, {y}
    </p>
  )}
/>
Kelebihan
Logic reuse tanpa inheritance
UI sangat fleksibel
Kekurangan
JSX menjadi sulit dibaca
 Bisa menimbulkan wrapper hell
2. Higher Order Components (HOC)
HOC adalah fungsi yang menerima komponen dan mengembalikan komponen baru dengan tambahan behavior.
const EnhancedComponent = withSomething(BaseComponent);

Contoh HOC (Auth Check)
function withAuth(Component: React.ComponentType<any>) {
  return function ProtectedComponent(props: any) {
    const isAuth = useAuthStore(state => state.isAuth);

    if (!isAuth) {
      return <p>Unauthorized</p>;
    }
    return <Component {...props} />;
  };
}

Penggunaan
const DashboardWithAuth = withAuth(Dashboard);
Kelebihan:
Cocok untuk logic lintas banyak komponen
Abstraksi kuat
Kekurangan:
Sulit di-debug
Props collision
Kurang eksplisit dibanding Hooks
3. Component Composition
Component Composition adalah pola menggabungkan komponen kecil untuk membentuk UI kompleks, tanpa inheritance atau HOC.
Ini adalah pola paling direkomendasikan di React modern.
Contoh Composition dengan children
function Card({ children }: { children: React.ReactNode }) {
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

Keunggulan:
Readable
Fleksibel
Mudah dikembangkan
Selaras dengan Hooks
4. Use Case & Anti-pattern
Kapan Menggunakan Pola Tertentu
.