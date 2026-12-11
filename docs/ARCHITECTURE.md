# EduCore 2.0 — teikenargitektuur

## Produkdoel
EduCore is 'n multi-gebruiker skoolbestuur- en akademiese intelligensieplatform vir Suid-Afrikaanse skole. Die kernwerkvloei verbind leerderregisters, CAPS/ATP-belynde assesserings, puntevaslegging, prestasie-analise en SPIP-opvolg.

## Beginsels
1. Een bron van waarheid: punte word een keer vasgelê en hergebruik.
2. Naspeurbaarheid: elke assessering, vraag, puntwysiging en intervensie het 'n ouditspoor.
3. CAPS/ATP-metadata: vrae kan aan graad, vak, kwartaal, onderwerp, kennisarea en vaardigheid gekoppel word.
4. Rolgebaseerde toegang: personeel sien slegs die skole, grade, klasse en leerders waarvoor hulle gemagtig is.
5. Menslike oordeel: outomatiese analise en SPIP-voorstelle is hulpmiddels; opvoeders bevestig interpretasies en intervensies.

## Kernmodules
- Skool- en gebruikersadministrasie
- Grade, klasse, vakke en leerderregister
- Assesseringsbouer met afdelings, vrae, maksimum punte en volgorde
- CAPS/ATP-kurrikulumtaksonomie
- Puntevaslegging: sigbladmodus en individuele leerdermodus
- Nasienvalidasie, afwesigheid, onvolledige punte en moderering
- Leerderprofiele en akademiese geskiedenis
- Vraag-, afdeling-, vaardigheids-, vak-, graad- en kwartaalontleding
- SPIP-beplanning, verantwoordelikhede, teikens, datums en opvolgmetings
- Verslae, uitvoere, rugsteun en ouditlogboek

## Aanbevole tegniese argitektuur
### Front end
- React + TypeScript
- Responsiewe webtoepassing met toeganklike vorms en sigbladagtige punte-invoer
- Server-state via 'n getipeerde API-laag; geen sensitiewe data in plaaslike berging nie

### Backend
- Node.js + TypeScript API (of 'n vergelykbare getipeerde backend)
- PostgreSQL as transaksionele databasis
- Veilige sessies/OIDC-aanmelding, wagwoordherstel en MFA-ondersteuning
- RBAC- en skoolvlak-datatoegang (tenant isolation)
- Agtergrondtake vir verslae, invoere en groot ontledings

### Sekuriteit en privaatheid
- HTTPS oral; geënkripteerde rugsteune en geheime buite bronkode
- Skool-/tenant-isolasie op API- en databasisvlak
- Minimum nodige persoonlike inligting; rolgebaseerde toegang
- Ouditspoor vir punte, assesserings, leerderstatus en SPIP-wysigings
- Beleid vir bewaring, uitwissing, rugsteun en insidenthantering
- POPIA-impakassessering, dataverwerkingsooreenkomste en verantwoordelike toegang moet voor produksie voltooi word

## Kern-datamodel
- School(id, name, year, settings)
- User(id, school_id, name, email, status)
- RoleAssignment(user_id, school_id, role, scope)
- Grade(id, school_id, number)
- Class(id, school_id, grade_id, name, year)
- Learner(id, school_id, learner_number, names, surname, status)
- ClassEnrollment(id, learner_id, class_id, start_date, end_date)
- Subject(id, school_id, name, phase)
- CurriculumTag(id, grade, subject_id, term, topic, knowledge_area, skill, curriculum_version)
- Assessment(id, school_id, grade_id, subject_id, term, title, date, status, created_by)
- AssessmentSection(id, assessment_id, title, sort_order)
- AssessmentQuestion(id, section_id, question_number, prompt_label, max_mark, curriculum_tag_id, sort_order)
- MarkEntry(id, assessment_question_id, learner_id, mark_value, status, captured_by, updated_at, moderated_by)
- InterventionPlan(id, school_id, learner_id nullable, class_id nullable, subject_id, assessment_id nullable, status)
- InterventionAction(id, plan_id, need, measurable_target, intervention, owner_id, start_date, due_date, follow_up_date)
- InterventionReview(id, action_id, review_date, evidence, outcome, next_step)
- AuditEvent(id, school_id, actor_id, entity_type, entity_id, action, before_json, after_json, created_at)

## Belangrike reëls
- Maksimum punte is groter as nul; 'n punt moet tussen nul en die vraag se maksimum wees.
- Afwesig, vrygestel en onvolledig is afsonderlike statustoestande; hulle word nooit stilweg as nul gereken nie.
- Afdeling- en assesseringstotale word uit vraevlakdata bereken, nie as onafhanklike handmatige waardes gestoor nie.
- Persentasies gebruik slegs toepaslike, geldige punte volgens die skool se assesseringsbeleid.
- Vraagontleding rapporteer die aantal geldige inskrywings en noem die noemer.
- CAPS/ATP-merkers word weergawebeheer; historiese assesserings behou die oorspronklike kurrikulumweergawe.
- SPIP-teikens bevat 'n basislyn, teiken, tydperk, verantwoordelike persoon, opvolgdatum en bewys van impak.

## Implementeringsfases
1. Domeinmodel, databasis, API-kontrakte en rol-/toegangsmodel.
2. Skool-, gebruiker-, graad-, klas-, vak- en leerderadministrasie.
3. Assesseringbouer en weergawebeheer vir vraestelle.
4. Punte-enjin, sigbladmodus, individuele modus, afwesighede en moderering.
5. Leerderprofiele en vraag-/vaardigheids-/klasanalise.
6. SPIP-werkvloei en opvolgmetings.
7. Verslae, CSV/XLSX-invoer/uitvoer, rugsteun, oudit en POPIA-gereedheid.
8. Toetsing, sekuriteitsoudit, loodsskool en produksie-ontplooiing.

## Huidige boustatus
Die huidige V2-branch bevat 'n interaktiewe front-end-prototipe wat assesserings kan bou, punte kan vaslê en plaaslike analise/SPIP-konsepte kan wys. Dit is nie 'n multi-gebruiker produksiestelsel nie. Dit gebruik browser localStorage en voorbeelddata; geen regte aanmelding, bediener, gedeelde databasis, API of rolgebaseerde sekuriteit is reeds geïmplementeer nie.
