# sequelize-documentation
- É um ORM typescript e node para Oracle, postgres, mysql, mariadb, sqlite e slq server.

- ORM (Object-Relational Mapper) é uma ferramenta que conecta objetos do código para tabelas de banco de dados, permitindo manipular dados com código em vez de SQL direto.

<br><br>

```
npm install sequelize BD_TYPE

npm install --save-dev sequelize-cli (save-dev, para instalar somente no ambiente de dev)

npm install BD_TYPE
```

<br><br>

**para criar pastas base (config, migrations, models, seeders)**
`npx sequelize-cli init`

<br><br>

**se precisar mudar alguma config, como mudar as pastas a cima da raiz do projeto, precisa criar um .sequelizerc**
```
// .sequelizerc
const path = require('path');

module.exports = {
  'config': path.resolve('./src/config', 'config.json'),
  'models-path': path.resolve('./src/models');
  'seeders-path': path.resolve('./src/seeders');
  'migrations-path': path.resolve('./src/migrations');
}
```

<br><br>

**em config/config.json, configure seu bd**

<br><br>

**Crie seus models**
- Modelos são a representação de dados no nosso código.

```
// para criar um model via sequelize-cli
npx sequelize-cli model:generate --name Pessoa --attributes nome:string,email:string,cpf:string,ativo:boolean,role:string
```

<br><br>

**Migração**

- migração é uma alteração incremental e rastreável no bd
- as migrações coordenam e rastreiam as alterações feitas nas tabelas

`npx sequelize-cli db:migrate`

<br><br>

**Populando o bd (seeders)**

`npx sequelize-cli seed:generate --name demo-pessoa`

// cheque o arquivo criado e popule com seus dados e depois: 

`npx sequelize-cli db:seed:all`

<br><br>

**MVC**

- Model - View - Controller: é um padrão de arquitetura.
- É um fluxo de integração entre o bd e o que é enviado ao cliente. Sendo model a representação dos dados no código, as views sendo o que é servido pelas rotas e o controller aquele que intermedia as rotas com o que é feito com os dados no bd
- FLUXO: CLIENTE -> ROUTE -> CONTROLLER -> MODEL -> BD -> MODEL -> CONTROLLER -> VIEW -> CLIENTE

<br><br>

```
 // PessoaController.js

const database = require('../models');

class PessoaController {
  static async pegaToda(req, res) {
    try {
      const listaDePessoas = await database.Pessoa.findall();
      return res.status(200).json(listaDePessoas);
    } catch (erro) {

    }
  }
}

module.exports = PessoaController;


// routes/pessoasRoute.js

const { Router } = require('express');
const PessoaController = require('../controllers/PessoaController.js');

const router = Router();

router.get('/pessoas', PessoaController.pegaTodas);

module.exports = router;


// routes/index.js

const express = require('express');
const pessoas = require('./pessoasRoute.js');

module.exports = app => {
  app.use (
    express.json(),
    pessoas,
  )
}


// src/app.js

const express = require('express');
const routes = require('./routes/index.js');

const app = express();

routes(app);

module.exports = app;
```

<br><br>

**Services**

```
// src/services/Services.js

const dataSource = require('../models');

class Services {
  constructor(nomeDoModel) {
    this.model = nomeDoModel;
  }

  async pegaTodosOsRegistro() {
    return dataSource[this.model].findAll();
  }
}

module.exports = Services;


// services/PessoaServices.ja

const Services = require('./Services.js');

class PessoaServices extends Service {
  constructor() {
    super('Pessoa');
  }
}

module.exports = PessoaServices;


// controllers/Controller.js

class Controller {
  constructor(entidadeService) {
    this.entidadeService = entidadeService;
  }

  async pegaTodos (req, res) {
    try {
      const listaDeRegistro = await this.entidadeService.pegaTodosOsRegistros();
      return res.status(200).json(listaDeRegistro);
    } catch (erro) {

    }
  }
}

module.exports = Controller;


// PessoaController.js

const Controller = require('./Controller.js');
const PessoaServices = require('../services/PessoaServices.js');

const pessoaService = new PessoaServices();

class PessoaController extends Controller {
  constructor() {
    super(pessoaServices);
  }
}

module.exports = PessoaController;


// pessoasRoute.js

...
const pessoaController = new PessoaController();
...
router.get('/pessoas', (req, res) => pesssoaController.pegaTodos(req, res));
...
```

**código completo em: <a href="https://github.com/alura-cursos/3374-nodejs-express-sequelize/tree/aula-3">Repositório Alura<a>**

<br><br>

**Associando tabelas e migrações**
```
// no arquivo da migração
...
data_inicio: {
  type: Sequelize.DATEONLY
},
docente_id: {
  allowNull: false,
  type: Sequelize.INTEGER,
  references: { model: 'pessoas', key: 'id' }
}
categoria_id: {
allowNull: false,
  type: Sequelize.INTEGER,
  references: { model: 'categorias', key: 'id' }
}
...
```

// se usa .hasMany para a ponta de saida do relacionamento e .belongsTo para a ponta de entrada do relacionamento: Pessoa ---> Matricula

```
// no arquivo do modelo
...
module.exports = (sequelize, DataTypes) => {
  class Pessoa extends Model {
    static associate(models) {
      Pessoa.hasMany(models.Curso, {
        foreignKey: 'docente_id'
      });
      Pessoa.hasMany(models.Matriculas, {
        foreignKey: 'estudante_id'
      });
    }
  }

  Pessoa.init({
  ...
}
...
```
- fazer a migração novamente para aplicar as alterações no bd

<br><br>

**Rotas e dependência de models**
- Tendo como exemplo que uma Pessoa pode estar matriculada em muitos cursos, a relação é de One Pessoa toMany Matricula.
- Então os métodos de Matricula para uma Pessoa terão a url da Pessoa como mãe: router.post('/pessoas/:estudanteId/matriculas', (req, res) => matriculaController.criaNovo(req,res));

<br><br>

**Para "apagar" sem retirar do bd"**
- Esse processo é chamado de *Soft delete* e é muito usado nos projetos comerciais.
- No Sequelize usamos o *paranoid*.

```
// pessoa.js
...
  Pessoa.init({
    nome: DataTypes...
    ...
  }, {
    sequelize,
    modelName: 'Pessoa',
    tableName: 'pessoas',
    paranoid: true,  
  }
  })
...
```

- adicionar uma coluna para referenciar o soft delete. Uma opção é criar um arquivo de migração para a criação desta coluna

```
// 238219-addcolumn-pessoa.js
'use strict';
/** @type {import('sequelize-cli').Migration } */
module.exports = {
  async up(queryInterface, Sequelize) {
    await queryInterface.addColumn('pessoas', 'deletedAt', {
      allowNull: true,
      type: Sequelize.DATE
    });
  },
  async down(queryInterface, Sequelize) {
    await queryInterface.removeColumn('pessoas', 'deletedAt');
  }
};
```

- refazer migração

<br><br>

**Criando escopos**
- Overfetching: quando trazemos mais dados do que o cliente precisa.

- Escopo é uma área ou um delimitação que queremos trabalhar.

```
// pessoa.js
...
  Pessoa.init({
    nome: DataTypes...
    ...
  }, {
    sequelize,
    modelName: 'Pessoa',
    tableName: 'pessoas',
    paranoid: true,
    defaultScope: {
      where: {
        ativo: true,
      }
    },
    scopes: {
      todosOsRegistros: {
        where: {}
      }
    }
  }
  })
...
```

```
// Services.js

...
async pegaRegistrosPorEscopo(escopo) {
  return dataSource[this.model].scope(escopo).findAll();
}
...
```

```
// PessoaServices.ja
...
  async pegaPessoasEscopoTodos() {
    const listaPessoas = await super.pegaRegistrosPorEscopo('todosOsRegistros');
    return listaPessoas;
  }
...
```

```
// PessoaController.js
...
  async pegaTodasAsPessoas(req, res) {
    try {
      const listaTodasAsPessoas = await pessoaServices.pegaPessoasEscopoTodos();
      return res.status(200).json(listaTodasAsPessoas);
    } catch(erro) {
      return res.status(500).json({ erro: erro.message });
    }
}
...
```

```
// pessoasRoute.js
...
router.get('/pessoas/todos', (req, res) => pessoaController.pegaTodasAsPessoas(req, res));
...
```

- Essas alterações não alteram os dados no bd, apenas o modelo e como ele interage com o bd.

<br><br>

**Validações no modelo**
- Para isso usamos *Constraints* que são limitações que damos ao que pode ser inserido no dado.
- Constraints são do bd e validações são feitas pelo ORM.
  
```
// pessoa.js
...
const isCpfValido = require('../../utils/validaCpfHelper.js');
...
Pessoa.init({
  nome: {
    type: DataTypes.STRING,
    validate: {
      len: {
        args: [3, 30],
        msg: 'o campo nome deve ter no mínimo 3 caracteres'
      }
    }
  },
  email: {
    type: DataTypes.STRING,
    validate: {
      isEmail: {
        args: true,
        msg: 'formato do email inválido'
      }
    }
  },
  cpf: {
    type: DataTypes.STRING,
    validate: {
      cpfEhValido: (cpf) => {
        if (!isCpfValido(cpf)) throw new Error('numero de CPF inválido');
      }
    }
  }
...
```

```
// src/utils/validaCpfHelper.js

module.exports = (cpf) => {
  if (cpf.length !== 11) return false;
  return true;
}
```

<br><br>

**Trabalhando com operadores**
- query params: ?data_inicial=23-01-01&data_final=2023-09-01
- controlador pega os paramêtros e passa para o services fazerem as queries.

<br><br>

**Transações**
- São alterações monitoradas fetias no bd, podendo ser um grupo de alterações em multiplias tabelas.
