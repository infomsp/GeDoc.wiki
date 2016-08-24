### catEncuestaSinAdmisionPlanilla

* plaId [**int**] : id de planilla
* plaFechaPlanilla [**datetime**]: fecha de la planilla
* usrId [**smallint**] : id de usuario de protur
* csId [**int**] : id de centro de salud
* encuestadorId [**int**] : id de encuestador de protur

###catEncuestaSinAdmisionCausa

* causaId [**int**] : id de causa
* causaNombre [**varchar(100)**] : nombre de la causa

### catEncuestaSinAdmisionDerivado (ahora es programado)

* derId [**int**] : id de derivado (existe en el código como programado)
* Descripcion [**varchar(5)**] : descripción

### catEncuestaSinAdmisionEncuestador

* encuestadorId [**int**] : id de encuestador
* encuestadorApyNom [**varchar(80)**] : nombre y apellido
* encuestadorDoc [**int**] : documento de encuestador
* csId [**int**] : el centro de salud al que está asignado el encuestador

### catEncuestaSinAdmisionPersona

* encId [**int**] : id de la tabla
* pacId [**bigint**] : id de paciente
* encCausa [**int**] : clave foránea de la causa, apunta al id de causas
* plaId [**int**] : id de planilla

### catEncuestaSinadmisionPersonaEspecialidad

* peId [**int**] : id de tabla
* encId [**int**] : id del encuestado
* espId [**smallint**] : id de especialidad
* programado [**int**] : si o no según es programado o no
* atendidoLocal [**smallint**] : si o no según es atendido local o no
* programadoEn [**int**] : centro de salud donde se programa
* programadoCuando [**datetime**] : fecha en la que se programa
* interconsulta [**smallint**] : si o no según es interconsulta o no
* derivado [**smallint**] : si viene derivado de otro centro de salud
* comentario [**varchar(MAX)**] : comentario

### catTurno

* turId	[**bigint**] : id de turno
* aghId	[**int**] : id de catAgendaHorario
* turFecha [**datetime**] : fecha de turno
* turEsProgramado [**bit**] : si el turno ha sido programado 
* pacId [**bigint** : id del paciente (f)
* tipoId [**smallint**] : tipo de turno (f) (admisionado, disponible, ortorgado o bloqueado)
* turEsSobreturno [**bit**] : si es sobreturno o no
* tipoId_Admision [**smallint**] : tipo de admisión (f) (admisionado, atendido por profesional, no atendido... etc)
* turHoraAtendido [**datetime**] : fecha y hora de atención
* turTipoAtencion [**smallint**] : 
* turPrimUlt [**varchar(2)**] : si la visita del paciente fue primera vez o ulterior
* csId	[**int**] : id centro de salud (f)
* tmbId	[**int**] : id tipo motivo bloqueo (f)
* turControlEmbarazo [**bit**] : si va por un control de embarazo o no 
* turFechaAdmisionado [**datetime**] : fecha y hora con la que se admisiona
* turTiempoDeEspera [**int**] : cantidad de minutos entre un turno y otro 
* turFechaInicioAtencion [**datetime**] :  fecha y hora en la que se comienza a atender a la persona (cuando pasa a atendido profesional)
* turFechaFinAtencion [**datetime**] : cuando finaliza la atención de un paciente y se atiende el siguiente
* turTiempoAtencion [**int**] : el tiempo total atendido
* turPrioridad	[**varchar(20)**] : prioridad asignada al paciente
* tbmId	[**int**] : turnos bloqueos masivos
* turProgramado	[**bit**] : pone un 1 si va "hoy" y se setea para "mañana"


### catPersona

* perId	[**int**] : id de persona
* perPadron [**bigint**] :
* perApellidoyNombre [**varchar(150)**]	: nombre y apellido
* tipoIdSexo [**smallint**] : id de sexo
* perFechaNacimiento [**datetime**] : fecha de nacimiento
* provId [**smallint**]	:
* perDNI [**int**] : documento de identidad
* perCUIL [**varchar(13)**] : cuil
* perTelefono [**varchar(50)**]	: teléfono fijo
* perCelular [**varchar(50)**] : teléfono móvil
* perEmail [**varchar(80)**] : casilla de correo electrónico
* perEsContratado [**bit**] :
* perAntiguedadAnios [**smallint**] :
* perAntiguedadMeses [**smallint**] :
* perAntiguedadDias [**smallint**] :
* secId	[**smallint**] :
* perObservaciones [** varchar(250) **]	:
* perAntiguedadAniosPago [**smallint**]	:
* perAntiguedadMesesPago [**smallint**] :
* perAntiguedadDiasPago [**smallint**] :
* perAntiguedadAniosVacaciones [**smallint**] :
* perAntiguedadMesesVacaciones [**smallint**] :
* perAntiguedadDiasVacaciones [**smallint**] :

### catAgenda

* agId [**int**] : id de la tabla
* perId [**int**] : id de persona
* conId [**int**] :
* csId [**int**] : id centro de salud
* espId [**smallint**] : id de especialidad
* agDuracion [**tinyint**] :
* agSobreturnos [**tinyint**] :
* agActivo [**bit**] :
