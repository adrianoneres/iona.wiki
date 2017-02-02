O sistema será desenvolvido inicialmente com o intuito de atender o cliente zero, no entanto precisamos pensar que a ideia é expandir depois.

Por este motivo precisamos atribuir o **id_clinic** em todas as tabelas. Por questão da dificuldade técnica de ficar gerenciando chaves compostas optei por não utiliza-las, no entanto, precisamos garantir que nossas queries tenham este tratamento em todas as consultas, sem exceção, ou correremos o risco de cruzar dados de clientes.

* **Clinic**
  * Long id
  * String name

* **Role** _serão regras padrão, o usuário não poderá alterar isso, será pré-definido. Inicialmente poderíamos ter somente "Profissional de saúde" e "Atendente/Recepcionista"_
  * Long id
  * String name

* **Country**
  * Long id
  * String name

* **State**
  * Long id
  * String name
  * Country id_country

* **City**
  * Long id
  * String name
  * State id_state

* **Phone**
  * Long id
  * String label _se é residencial, comercial, celular - verificar a possibilidade de ser um enum_
  * Boolean available_for_message_apps _na tela seria um checkbox indicando se está disponível para aplpicativos de mensagens, como o "Whatsapp"_
  * Integer country_code _nem precisamos mostrar para o usuário na primeira versão, podemos atribuir automaticamente, mas vamos deixar preparado para evolução_
  * Integer area_code
  * Integer phone_number _integer porque vamos controlar máscara somente na aplicação, assim economizamos storage no BD_

* **Email**
  * Long id
  * String label _pessoal ou profissional- verificar a possibilidade de ser um enum_
  * String email

* **Address**
  * Long id
  * String label _residencial ou comercial - verificar a possibilidade de ser um enum_
  * String address_1
  * String address_2
  * Integer number
  * Boolean no_number
  * City id_city

* **Contact**
  * Long id
  * List<Phone> phones
  * List<Email> emails
  * List<Address> addresses

* **Person** _Abstract_
  * String name
  * LocalDate birthdate
  * Contact id_contact

* **Professional** extends Person _não adicionar a lista de horários aqui para evitar overload nas buscas. Sempre que precisarmos buscar os horários faremos uma consulta específica na tabela correspondente_
  * Long id
  * Clinic id_clinic
  * Role id_role
  * Boolean admin _se o profissional é administrador da clinica_

* **Client extends Person**
  * Long id
  * Clinic id_clinic

* **Appointment**
  * Long id
  * Clinic id_clinic
  * Professional id_professional_reporter _quem cadastrou_
  * Professional id_professional_assignee _profissional de saúde com quem será a consulta_
  * Client id_client
  * LocalDateTime date_time
  * String note