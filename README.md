# FormulaD (Formula Dirt) 🏎️💨

Projeto de engenharia mecânica e desenvolvimento completo de um kart off-road de baixo centro de gravidade (**FormulaD**), abrangendo concepção estrutural do chassi tubular, geometria de suspensão independente, trem de força e documentação executiva de fabricação.

## 🎯 Objetivos do Projeto
- **Baixo Centro de Gravidade (CG):** Arquitetura rebaixada com tração traseira e eixo rígido (*spool*).
- **Eficiência Estrutural:** Treliça espacial otimizada em padrão Warren (zigue-zague) para alta rigidez torcional com menor massa e menos entalhes de solda.
- **Fabricação & Custo Controlado:** Dimensionamento baseado em barras comerciais de 6 m (aço carbono SAE 1020) com aproveitamento de cortes e lista de materiais automatizada.

## 🛠️ Especificações do Chassi Tubular (Aço SAE 1020)

| Subsistema | Bitola do Tubo | Metragem Estimada | Barras (6 m) | Peso Líquido Est. |
| :--- | :--- | :---: | :---: | :---: |
| **Gaiola / Célula de Sobrevivência** | Redondo 1.1/2" × 2,65 mm | ~27,45 m | 5 | ~63,7 kg |
| **Assoalho Estrutural** | Redondo 1.1/4" × 2,00 mm | 13,14 m | 3 | ~19,3 kg |
| **Triangulações / Cofre / Para-choques** | Redondo 1" × 2,00 mm | ~24,75 m | 5 | ~28,5 kg |
| **Total do Chassi** | — | **~65,34 m** | **13 barras** | **~111,5 kg** |

## 📂 Estrutura do Repositório
- `/cad`: Arquivos `.dwg` das vistas, treliças do assoalho/gaiola e pranchas padrão (`FD-B`).
- `/bom`: Planilhas de lista de materiais (BOM), corte de barras e orçamento vinculadas via `DATALINK`.
- `/docs`: Desenhos plotados em PDF e memoriais de cálculo.

## 🚧 Status Atual
- [x] Arquitetura base e treliça do assoalho (`1.1/4" × 2,00 mm` — 13,14 m)
- [x] Estimativa preliminar da gaiola (`1.1/2" × 2,65 mm`) e triangulações (`1" × 2,00 mm`)
- [x] Padronização de carimbo técnico (`FD-B`) e tabela BOM
- [ ] Detalhamento final em 3D dos nós da célula de sobrevivência
- [ ] Geometria e dimensionamento das bandejas de suspensão (braços A)
- [ ] Suportes de motor (250cc) e transmissão traseira
