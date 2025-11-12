# Marketboss-
marketboss/
├─ pages/
│  ├─ index.js           → Home / Landing Page
│  ├─ produtos.js        → Lista de produtos
│  ├─ produto/[id].js    → Página do produto
│  ├─ checkout.js        → Página de checkout
│  ├─ login.js           → Login simulado
│  └─ _app.js            → Configuração global
├─ components/
│  ├─ Header.js
│  ├─ Footer.js
│  ├─ ProdutoCard.js
│  └─ Button.js
├─ styles/
│  └─ globals.css
├─ package.json
└─ next.config.js{
  "name": "marketboss",
  "version": "1.0.0",
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start"
  },
  "dependencies": {
    "next": "13.5.5",
    "react": "18.2.0",
    "react-dom": "18.2.0",
    "tailwindcss": "^3.5.0"
  }
}/** @type {import('tailwindcss').Config} */
module.exports = {
  content: ["./pages/**/*.{js,ts,jsx,tsx}", "./components/**/*.{js,ts,jsx,tsx}"],
  theme: {
    extend: {},
  },
  plugins: [],
};import '../styles/globals.css'

export default function App({ Component, pageProps }) {
  return <Component {...pageProps} />
}import { useRouter } from 'next/router'
import Header from '../../components/Header'
import Footer from '../../components/Footer'
import Link from 'next/link'

const produtos = [
  { id: '1', nome: "Curso de Marketing", preco: "R$97", descricao: "Aprenda marketing digital do zero" },
  { id: '2', nome: "E-book de Finanças", preco: "R$49", descricao: "Organize suas finanças pessoais" }
]

export default function Produto() {
  const router = useRouter()
  const { id } = router.query
  const produto = produtos.find(p => p.id === id)

  if (!produto) return <p>Produto não encontrado</p>

  return (
    <div>
      <Header />
      <main className="p-8">
        <h1 className="text-3xl font-bold">{produto.nome}</h1>
        <p className="my-4">{produto.descricao}</p>
        <p className="font-semibold mb-4">{produto.preco}</p>
        <Link href="/checkout" className="bg-green-600 text-white px-4 py-2 rounded">
          Finalizar Compra
        </Link>
      </main>
      <Footer />
    </div>
  )
}import Header from '../components/Header'
import Footer from '../components/Footer'

export default function Checkout() {
  return (
    <div>
      <Header />
      <main className="p-8">
        <h1 className="text-3xl font-bold mb-6">Checkout</h1>
        <p>Este é um checkout simulado. Depois podemos integrar Stripe, PagSeguro ou Mercado Pago.</p>
        <button className="mt-4 bg-blue-600 text-white px-4 py-2 rounded">Confirmar Pagamento</button>
      </main>
      <Footer />
    </div>
  )
}import { useRouter } from 'next/router'

export default function Login() {
  const router = useRouter()

  const handleLogin = () => {
    // Login simulado
    router.push('/')
  }

  return (
    <div className="flex items-center justify-center h-screen">
      <div className="border p-8 rounded shadow w-96">
        <h1 className="text-2xl font-bold mb-4">Login</h1>
        <input type="email" placeholder="Email" className="w-full mb-2 p-2 border rounded"/>
        <input type="password" placeholder="Senha" className="w-full mb-4 p-2 border rounded"/>
        <button onClick={handleLogin} className="w-full bg-blue-600 text-white py-2 rounded">Entrar</button>
      </div>
    </div>
  )
}import Link from 'next/link'

export default function Header() {
  return (
    <header className="bg-gray-800 text-white p-4 flex justify-between">
      <h1 className="font-bold">MarketBoss</h1>
      <nav>
        <Link href="/" className="mr-4">Home</Link>
        <Link href="/produtos">Produtos</Link>
      </nav>
    </header>
  )
}export default function Footer() {
  return (
    <footer className="bg-gray-800 text-white p-4 mt-8 text-center">
      &copy; 2025 MarketBoss. Todos os direitos reservados.
    </footer>
  )
}
