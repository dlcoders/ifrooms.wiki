# Sistema de Gerenciamento de Salas (IFRooms)

O IFRooms é um sistema que visa aprimorar o gerenciamento das reservas de salas no IFRN Campus Pau dos Ferros. Este sistema proporcionará uma série de funcionalidades essenciais para facilitar o processo de reserva e melhorar a eficiência da administração da instituição. Hoje, a administração dos requerimentos de reserva é por meio do Sistema Unificado de Administração Pública (SUAP). O acesso à aplicação se dará por meio de aplicação web implementada com o framework Django, além de outras tecnologias como bibliotecas externas e banco de dados PostgreSQL.

Os usuários terão diferentes níveis de acesso de acordo com as funções exercidas no campus, onde serão classificados em: gerente, administrador e servidores com permissão para reservar salas ou laboratórios, com permissões específicas para cada função. O gerente será responsável por alterar esses níveis de acesso ao sistema, incluindo ou removendo permissões dos usuários. O administrador será o responsável pelo deferimento do pedido de reserva de sala realizado pelos servidores.

O sistema exibirá a lista de salas do campus, permitindo ao servidor selecionar a sala desejada para que seja feita a verificação de disponibilidade. Esta listagem também poderá ser refinada através de filtros, que podem abranger, por exemplo: blocos, cursos, disciplinas, equipamentos, horários e etc. Quando a sala é selecionada o usuário será encaminhado para uma nova página que exibirá uma breve descrição do espaço, bem como seu status de disponibilidade, localização, capacidade, equipamentos disponíveis e fotos.

O sistema permitirá ao servidor fazer reservas de salas, sendo esta reserva deferida ou não pelo administrador, que avaliará as condições do laboratório ou da sala no que diz respeito à manutenção, funcionalidade do espaço, condições de equipamentos necessários e logística empregado.

O sistema também manterá um histórico completo de todas as reservas, incluindo datas, horários, usuários responsáveis e status das reservas, além da possibilidade dos requerentes de agendamentos avaliarem a qualidade das salas e fornecer um feedback sobre a experiência de reserva.

Principais Funcionalidades:

- Cadastrar e a manter permissões dos usuários do sistema.
- Cadastrar e a manter salas e laboratórios.
- Cadastrar e a manter reservas de salas ou laboratórios.
- Visualizar histórico das reservas solicitadas
- Visualizar calendário geral exibindo as reservas, geral e individual.
