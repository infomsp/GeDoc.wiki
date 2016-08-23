### catEncuestaSinAdmisionPlanilla

* plaId : id de planilla
* plaFechaPlanilla : fecha de la planilla
* usrId : id de usuario de protur
* csId : id de centro de salud
* encuestadorId : id de encuestador de protur

###catEncuestaSinAdmisionCausa

* causaId : id de causa
* causaNombre : nombre de la causa

### catEncuestaSinAdmisionDerivado (ahora es programado)

* derId : id de derivado (existe en el código como programado)
* Descripcion : descripción

### catEncuestaSinAdmisionEncuestador

* encuestadorId : id de encuestador
* encuestadorApyNom : nombre y apellido
* encuestadorDoc : documento de encuestador
* csId : el centro de salud al que está asignado el encuestador

### catEncuestaSinAdmisionPersona

* encId : id de la tabla
* pacId : id de paciente
* encCausa : clave foránea de la causa, apunta al id de causas
* plaId : id de planilla

### catEncuestaSinadmisionPersonaEspecialidad

* peId : id de tabla
* encId : id del encuestado
* espId : id de especialidad
* programado : si o no según es programado o no
* atendidoLocal : si o no según es atendido local o no
* programadoEn : centro de salud donde se programa
* programadoCuando : fecha en la que se programa
* interconsulta : si o no según es interconsulta o no
* derivado : si viene derivado de otro centro de salud
* comentario : comentario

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
