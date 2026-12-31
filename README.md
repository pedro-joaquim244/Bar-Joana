# Bar Joana | Sistema de pedidos em PHP

Projeto educacional de cardápio e pedidos em PHP puro, com interfaces de cliente e administração em modo demonstrativo.

![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white) ![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white) ![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white) ![MySQL](https://img.shields.io/badge/MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)

## Destaques do projeto

- Cardápio, carrinho, histórico e detalhes de pedido.
- Telas de login, cadastro, perfil e gestão de vendas.
- Componentes reutilizáveis e estrutura preparada para evolução com banco de dados.

Projeto de cardápio/pedidos com **PHP puro**, organizado para **reaproveitar componentes** (header, footer, cards) e permitir rodar **DEMO estática** para aulas e apresentações, ou **modo dinâmico** (com banco e sessões) quando necessário.

## Executar localmente

1) Tenha o PHP instalado.  
2) Na **raiz do projeto**, rode:

```bash
php -S localhost:3000 -t public
```

3) Acesse: http://localhost:3000

> Dica: sempre iniciar na **pasta raiz** para que os `include` relativos funcionem sem dor de cabeça.

---

## Estrutura de pastas (sugerida)

```
fastfood/
├─ app/
│  ├─ config/
│  │  ├─ conexao.php        # conexão com MySQL (modo dinâmico)
│  │  └─ auth.php           # login, logout, guards (dinâmico)
│  └─ components/
│     ├─ header.php
│     └─ footer.php
│
├─ public/
│  ├─ index.php             # redireciona pelo tipo de usuario
│  ├─ login.php             # DEMO estático já pronto
│  ├─ criar-conta.php       # DEMO estático já pronto
│  ├─ perfil.php            # DEMO estático já pronto
│  ├─ usuario/
│  │  ├─ index.php          # home (cliente)
│  │  ├─ cardapio.php       # DEMO estático já pronto
│  │  ├─ carrinho.php       # DEMO estático já pronto
│  │  ├─ compras.php        # DEMO estático já pronto
│  │  └─ detalhes-pedido.php# DEMO estático já pronto
│  └─ admin/
│     ├─ index.php          # DEMO estático já pronto
│     ├─ vendas.php         # DEMO estático já pronto
│     ├─ detalhes-venda.php # DEMO estático já pronto
│     └─ editar-produto.php # DEMO estático já pronto
│
└─ assets/
   ├─ css/
   │  ├─ reset.css
   │  ├─ header.css
   │  ├─ footer.css
   │  ├─ home-usuario.css
   │  ├─ carrinho.css
   │  ├─ criar-conta.css
   │  ├─ login.css
   │  ├─ perfil.css
   │  ├─ editar-produto.css
   │  ├─ vendas.css
   │  └─ detalhes-venda.css
   ├─ imgs/
   │  └─ produtos/
   │     ├─ fake-donut.jpg
   │     └─ fake-milkshake.jpg

```

---

## Modos de execução

### 1) DEMO Estático (para aula/apresentação)
- As páginas **não** processam POST, não consultam DB e não dependem de sessão.
- Os **includes** (`conexao.php`, `auth.php`, `header.php`, `footer.php`) são **mantidos** para preservar a arquitetura.
- Itens e valores **fakes** (hardcoded) garantem previsibilidade.

### 2) Dinâmico (produção/treino avançado)
- Reative os trechos de validação, queries e actions.
- Garanta tables: `usuarios`, `produtos`, `carrinho`, `pedidos`, `itens_pedido`.
- Configure `app/config/conexao.php` com suas credenciais:

```php
<?php
$host = 'localhost';
$user = 'seu_usuario';
$pass = 'sua_senha';
$db   = 'fastfood';

$conn = new mysqli($host, $user, $pass, $db);
if ($conn->connect_error) {
  die('Falha na conexão: ' . $conn->connect_error);
}
```
> Obs.: No modo dinâmico, reative também as validações/guards em cada página.


## Uso

Uso educacional. Faça bom proveito nas suas adaptações.

---

Desenvolvido por [Pedro Joaquim](https://github.com/pedro-joaquim244).
