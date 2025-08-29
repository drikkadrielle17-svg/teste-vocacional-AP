<!DOCTYPE html>
<html lang="pt-br">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Quiz Vocacional Completo</title>
<style>
  body { font-family: 'Arial', sans-serif; background: linear-gradient(135deg, #f9f0ff, #fff); display: flex; justify-content: center; align-items: center; min-height: 100vh; margin: 0; }
  .container { background: #fff; padding: 30px; border-radius: 25px; box-shadow: 0 15px 30px rgba(0,0,0,0.15); max-width: 750px; width: 100%; }
  h1 { text-align: center; color: #a24de3; margin-bottom: 5px; }
  .aviso { text-align: center; font-size: 0.9em; color: #555; margin-bottom: 20px; }
  .progress { height: 12px; background: #e0d6f9; border-radius: 10px; overflow: hidden; margin-bottom: 20px; }
  .progress-bar { height: 100%; width: 0; background: #a24de3; transition: width 0.3s; }
  p { font-size: 1.1em; margin-bottom: 15px; }
  .opcao { margin: 10px 0; padding: 15px; background: #f3e5ff; border-radius: 18px; cursor: pointer; transition: 0.2s; box-shadow: 0 4px 10px rgba(0,0,0,0.05); }
  .opcao:hover { background: #d1b3ff; }
  .resultado { background: #d1ffd1; padding: 25px; border-radius: 20px; text-align: left; margin-top: 20px; }
  .perfil-title { font-weight: bold; font-size: 1.3em; margin-bottom: 10px; color: #4b2ca6; }
  .subtitulo { font-weight: bold; margin-top: 10px; color: #333; }
  .descricao { margin-bottom: 10px; color: #444; }
</style>
</head>
<body>
<div class="container">
<h1>Simulação de Teste Vocacional 🎓</h1>
<p class="aviso">⚠️ Este teste é apenas uma **simulação para reflexão acadêmica**. Não substitui avaliação psicológica profissional.</p>
<div class="progress"><div class="progress-bar" id="progressBar"></div></div>
<div id="quiz"></div>
<div id="resultado" class="resultado" style="display:none;"></div>
</div>
<script>
const perguntas = [
  { enunciado: 'Quando penso em meu futuro, eu me vejo:', opcoes: ['Ajudando pessoas', 'Criando algo novo', 'Liderando projetos', 'Lidando com números', 'Cuidando da natureza/animais'] },
  { enunciado: 'No meu tempo livre, prefiro:', opcoes: ['Conversar com amigos', 'Desenhar ou criar', 'Organizar eventos', 'Resolver quebra-cabeças', 'Explorar a natureza'] },
  { enunciado: 'Eu sou bom em:', opcoes: ['Entender pessoas', 'Expressar ideias criativas', 'Convencer e motivar', 'Raciocínio lógico', 'Atividades práticas/manual'] },
  { enunciado: 'Se tivesse que ensinar algo, seria:', opcoes: ['Como lidar com emoções', 'Atividade artística', 'Falar em público', 'Matemática ou lógica', 'Natureza, esportes ou saúde'] },
  { enunciado: 'Para mim, é essencial que meu trabalho:', opcoes: ['Impacte positivamente pessoas', 'Permita criatividade', 'Ofereça liderança', 'Traga desafios intelectuais', 'Seja prático e dinâmico'] },
  { enunciado: 'Gosto mais de atividades que:', opcoes: ['Ajudam pessoas', 'Envolvem criação', 'Exigem planejamento', 'Exigem análise', 'Envolvem ação'] },
  { enunciado: 'Prefiro trabalhar:', opcoes: ['Com pessoas', 'Com ideias', 'Com equipes', 'Com números/dados', 'Com a natureza'] },
  { enunciado: 'Me sinto mais satisfeito quando:', opcoes: ['Alguém agradece minha ajuda', 'Crio algo novo', 'Conduzo um projeto', 'Resolvo um problema difícil', 'Cuido de algo vivo'] },
  { enunciado: 'Tenho facilidade em:', opcoes: ['Ouvir e aconselhar', 'Expressar sentimentos', 'Organizar pessoas', 'Planejar estratégias', 'Executar tarefas práticas'] },
  { enunciado: 'Meu estilo de aprendizado é:', opcoes: ['Social e colaborativo', 'Criativo e exploratório', 'Estruturado e competitivo', 'Analítico e lógico', 'Prático e sensorial'] },
  { enunciado: 'Gosto de desafios que:', opcoes: ['Envolvam pessoas', 'Exijam criatividade', 'Exijam liderança', 'Sejam intelectuais', 'Sejam físicos/práticos'] },
  { enunciado: 'Meu ambiente ideal de trabalho é:', opcoes: ['Colaborativo', 'Inspirador', 'Dinâmico', 'Organizado e técnico', 'Aberto e natural'] },
  { enunciado: 'Quando penso em profissão, prefiro:', opcoes: ['Ajudar', 'Criar', 'Gerir', 'Analisar', 'Cuidar'] },
  { enunciado: 'Meu hobby favorito envolve:', opcoes: ['Socializar', 'Artes e criações', 'Organizar eventos', 'Jogos e lógica', 'Esportes ou natureza'] },
  { enunciado: 'Sinto-me mais realizado quando:', opcoes: ['Contribuo para pessoas', 'Faço arte', 'Lidero algo', 'Resolvo problemas', 'Trabalho com a natureza'] },
  { enunciado: 'Meu estilo de projeto preferido:', opcoes: ['Ajudar a comunidade', 'Projetos criativos', 'Projetos de liderança', 'Projetos de análise', 'Projetos práticos'] },
  { enunciado: 'Minha abordagem para resolver problemas:', opcoes: ['Empática', 'Criativa', 'Estratégica', 'Lógica', 'Prática'] },
  { enunciado: 'Valorizo em uma profissão:', opcoes: ['Impacto social', 'Liberdade criativa', 'Oportunidades de liderança', 'Desafio intelectual', 'Trabalho manual ou ativo'] },
  { enunciado: 'Ao escolher uma carreira, considero:', opcoes: ['Relacionamento com pessoas', 'Criatividade', 'Crescimento', 'Estabilidade intelectual', 'Trabalho prático'] },
  { enunciado: 'Meu tipo de tarefa favorita é:', opcoes: ['Ajudar alguém', 'Criar algo', 'Organizar atividades', 'Resolver problemas', 'Trabalhar com coisas concretas'] }
];

const perfis = {
  0: {titulo: 'Área de Humanas e Saúde', descricao: 'Possíveis carreiras: Psicologia, Serviço Social, Pedagogia, Enfermagem, Medicina. \nHabilidades predominantes: empatia, comunicação e cuidado com pessoas. \nSugestões acadêmicas: cursos focados em humanas, saúde ou educação. \nReflexão: você valoriza impacto social e ajudar o próximo.'},
  1: {titulo: 'Área de Artes e Comunicação', descricao: 'Possíveis carreiras: Jornalismo, Publicidade, Design, Artes, Moda. \nHabilidades predominantes: criatividade, expressão artística, inovação. \nSugestões acadêmicas: cursos de artes, comunicação ou design. \nReflexão: você gosta de criar e expressar ideias de forma original.'},
  2: {titulo: 'Área de Gestão e Negócios', descricao: 'Possíveis carreiras: Administração, Marketing, Direito, Relações Internacionais. \nHabilidades predominantes: liderança, planejamento, organização. \nSugestões acadêmicas: cursos de gestão, direito ou economia. \nReflexão: você gosta de tomar decisões e coordenar projetos.'},
  3: {titulo: 'Área de Exatas e Tecnologia', descricao: 'Possíveis carreiras: Engenharia, Ciência da Computação, Contabilidade, Estatística. \nHabilidades predominantes: lógica, análise, raciocínio técnico. \nSugestões acadêmicas: cursos de exatas, tecnologia ou matemática. \nReflexão: você gosta de desafios intelectuais e resolver problemas complexos.'},
  4: {titulo: 'Área de Ciências Biológicas e Aplicadas', descricao: 'Possíveis carreiras: Biologia, Agronomia, Educação Física, Nutrição, Veterinária. \nHabilidades predominantes: prática, cuidado com seres vivos, atenção a detalhes. \nSugestões acadêmicas: cursos de biológicas ou aplicadas. \nReflexão: você gosta de trabalhar com atividades concretas e natureza.'}
};

let respostas = [];
let atual = 0;

function mostrarPergunta(){
  const quiz = document.getElementById('quiz');
  quiz.innerHTML = '';
  const p = document.createElement('p');
  p.textContent = perguntas[atual].enunciado;
  quiz.appendChild(p);
  perguntas[atual].opcoes.forEach((opcao,i)=>{
    const btn = document.createElement('div');
    btn.className = 'opcao';
    btn.textContent = opcao;
    btn.onclick = ()=>{responder(i);};
    quiz.appendChild(btn);
  });
  const barra = document.getElementById('progressBar');
  barra.style.width = ((atual)/perguntas.length*100)+'%';
}

function responder(i){
  respostas.push(i);
  atual++;
  if(atual < perguntas.length){
    mostrarPergunta();
  } else {
    mostrarResultado();
  }
}

function mostrarResultado(){
  const quiz = document.getElementById('quiz');
  const resultadoDiv = document.getElementById('resultado');
  quiz.style.display = 'none';
  const soma = [0,0,0,0,0];
  respostas.forEach(r=>{ soma[r] += 1; });
  const maior = soma.indexOf(Math.max(...soma));
  resultadoDiv.style.display = 'block';
  const perfil = perfis[maior];
  resultadoDiv.innerHTML = `<div class='perfil-title'>${perfil.titulo}</div><p class='descricao'>${perfil.descricao.replace(/\\n/g,'<br>')}</p>`;
}

mostrarPergunta();
</script>
</body>
</html>
