<a href="https://mikeshiryu.github.io/tdhub-showcase/demo/"><img src="./assets/readme/capa.png" width="100%" alt="T&amp;D Hub. Todo treinamento com dono, prazo e resultado"></a>

# T&D Hub

O gestor pede, eu planejo, aplico e mostro o resultado no mesmo lugar. O relatório do trimestre sai pronto, com prazo cumprido, horas de aula e satisfação.

**[Abrir a demonstração](https://mikeshiryu.github.io/tdhub-showcase/demo/)** | [A história no site](https://mikeshiryu.github.io/projetos/td-hub/)

Sistema do chatPro, onde trabalho. O código é da empresa e fica fechado. A demonstração usa dados fictícios.

<a href="https://mikeshiryu.github.io/tdhub-showcase/demo/"><img src="./assets/readme/demo.gif" width="100%" alt="Demonstração em movimento: T&amp;D Hub, com dados fictícios"></a>

## O caminho de um treinamento

<p>
  <picture>
    <source media="(max-width: 640px)" srcset="./assets/readme/fluxo-td-hub-celular.svg">
    <img src="./assets/readme/fluxo-td-hub.svg" width="100%" alt="Caminho do dado em T&amp;D Hub. 1, Pedido: o gestor abre a demanda com prazo. 2, Turma: aula, presença e prova. 3, Pesquisa: link aberto, resposta sem login. 4, Regra dos 3: o banco segura até a terceira resposta. 5, Relatório: prazo, horas de aula e NPS.">
  </picture>
</p>

## Decisões técnicas

| Escolhi | Em vez de | Porque |
|---|---|---|
| Quem respondeu numa tabela, o que foi respondido em outra | Esconder o nome só na tela | Sem coluna ligando as duas, não existe o que vazar |
| Conferir o mínimo de três respostas no banco | Conferir na tela | Qualquer acesso passa pela mesma regra |
| Guardar a data da turma como dia de calendário | Data com hora e fuso | Dia 10 é dia 10 em toda tela e em todo relatório |
| Desenhar a prova em CSS de impressão | Biblioteca de PDF | O navegador já imprime, e a margem segura tem teste |
| Duas versões da camada de dados, exemplo e produção | Tela falando direto com o banco | Dá para abrir o sistema e testar cada papel sem conta |

## Um pedaço por dentro

A regra das três respostas cabe em uma função. Com duas respostas, a consulta volta vazia.

```sql
create function resultado(pesquisa uuid)
returns table (nota numeric, respostas bigint)
language sql stable security definer set search_path = public
as $$
  select avg(r.nota), count(*)
  from respostas r
  where r.pesquisa_id = pesquisa
  having count(*) >= 3;
$$;
```

Exemplo escrito para este README. O código do sistema é fechado.

## Do que é feito

| Peça | Onde entra |
|---|---|
| React, TypeScript e Tailwind | Telas de administrador, treinador e gestor |
| Supabase e PostgreSQL | Login, dados e permissão por linha |
| CSS de impressão | Prova e gabarito comentado |
| Testes automáticos | Mais de 2.200, para proteger o que já funciona |

<details>
<summary><b>Ver as telas</b></summary>
<br>

| <img src="./assets/readme/tela-relatorios.png" width="100%" alt="O trimestre pronto para mostrar à gestão"> | <img src="./assets/readme/tela-turmas.png" width="100%" alt="Cada turma com conclusão, engajamento e pontos"> |
|---|---|
| O trimestre pronto para mostrar à gestão | Cada turma com conclusão, engajamento e pontos |

| <img src="./assets/readme/tela-inicio.png" width="100%" alt="O dia começa pelo que vence primeiro"> | <img src="./assets/readme/tela-demandas.png" width="100%" alt="Pedidos com prazo e horas registradas"> |
|---|---|
| O dia começa pelo que vence primeiro | Pedidos com prazo e horas registradas |

<img src="./assets/readme/tela-resultado.png" width="100%" alt="Reação, aprendizagem e retenção de cada turma">

Reação, aprendizagem e retenção de cada turma

</details>

---

Michael Wanderson | [Perfil](https://github.com/Mikeshiryu) | [Site](https://mikeshiryu.github.io/) | [LinkedIn](https://www.linkedin.com/in/michael-wanderson-5aba862b7/)
