# Posto Bom

Site institucional da rede Posto Bom para quem abastece, cuida do carro e resolve compras e serviços no mesmo lugar.

🌐 **Site:** [https://postobom.vercel.app/](https://postobom.vercel.app/)  
📂 **Repositório:** [github.com/JorgeRamalho/Postobom](https://github.com/JorgeRamalho/Postobom)

## Sobre

O Posto Bom reúne, numa única página, combustível com desconto, troca de óleo parcelada, mini mercado, farmácia, banco, lavanderia, autosserviço e espaço pet 24 horas. O site apresenta essa conveniência com a identidade visual da marca, para o motorista ver o que o posto oferece sem sair de um só endereço.

## Funcionalidades

- Cabeçalho com a logomarca e links para serviços, promoções, conveniência e contato
- Destaque inicial com o slogan “Tudo que você precisa. Num só lugar.” e os diferenciais de 24 horas, óleo em 10x e mini mercado de A a Z
- Grade com oito serviços: desconto no combustível, troca de óleo em 10x sem juros, mini mercado, farmácia, banco, lavanderia, espaço pet 24 horas e autosserviço
- Promoções de combustível com até 15% de desconto, troca de óleo sem juros e perecíveis frescos todos os dias
- Fotos de combustível, conveniência e serviços, seguidas da paleta de cores e dos degradês usados no site
- Rodapé com a lista de serviços, a conveniência e um bloco de contato

## Tecnologias

- React 19
- TypeScript
- Vite
- HTML e CSS
- Google Fonts (Montserrat e Poppins)

## Como executar

É necessário ter o Node.js instalado para usar o npm.

```bash
git clone https://github.com/JorgeRamalho/Postobom.git
cd Postobom
npm install
npm run dev
```

O site abre em `http://localhost:5173`.

Para gerar a versão de produção e abri-la localmente:

```bash
npm run build
npm run preview
```

A pré-visualização abre em `http://localhost:4173`.

## Estrutura do projeto

| Pasta ou arquivo | Função |
| --- | --- |
| `index.html` | Página de entrada do site |
| `src/components/` | Cabeçalho, destaque, serviços, promoções, paleta e rodapé |
| `src/data/services.ts` | Textos dos serviços e das promoções |
| `src/theme/` | Cores, tipografia e logomarca |
| `public/` | Arquivos públicos, incluindo a logo |
| `vite.config.ts` | Configuração do Vite e da porta 5173 |

## Autor

**Jorge R. Barbosa**  
💼 LinkedIn: [jorge-ramalho-barbosa-aabb0417b](https://www.linkedin.com/in/jorge-ramalho-barbosa-aabb0417b/)  
👾 GitHub: [JorgeRamalho](https://github.com/JorgeRamalho)  
☎️ Contato: (41) 99143-4153

## Licença

Este projeto está sob a licença MIT.
