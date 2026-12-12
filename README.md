# PROJECT1_HEALTH
SET ROLE dr_nkeng;
SET app.clinic_id = 'DLA';

INSERT INTO patient_visits (clinic_id, patient_name, diagnosis)
VALUES ('DLA', 'Eto Paul', 'Malaria Checkup');
SELECT * FROM patient_visits;

INSERT INTO patient_visits (clinic_id, patient_name, diagnosis)
VALUES ('YDE', 'Biya Marie', 'Routine Lab');

RESET ROLE;
EXPLAIN SELECT * FROM patient_visits WHERE clinic_id = 'DLA';


CREATE TABLE patient_visits (
    visit_id      BIGSERIAL,
    clinic_id     VARCHAR(10) NOT NULL,
    patient_name  TEXT NOT NULL,
    diagnosis     TEXT NOT NULL,
    recorded_by   TEXT DEFAULT current_user,
    PRIMARY KEY (visit_id, clinic_id)
) PARTITION BY LIST (clinic_id);


CREATE TABLE patient_visits_dla PARTITION OF patient_visits
    FOR VALUES IN ('DLA');

CREATE TABLE patient_visits_yde PARTITION OF patient_visits
    FOR VALUES IN ('YDE');

GRANT SELECT, INSERT, UPDATE ON patient_visits TO clinic_doctors;
GRANT USAGE, SELECT ON SEQUENCE patient_visits_visit_id_seq TO clinic_doctors;

ALTER TABLE patient_visits ENABLE ROW LEVEL SECURITY;
ALTER TABLE patient_visits FORCE ROW LEVEL SECURITY;


CREATE POLICY clinic_rls_policy ON patient_visits
    FOR ALL TO clinic_doctors
    USING (clinic_id = current_setting('app.clinic_id', true))
    WITH CHECK (clinic_id = current_setting('app.clinic_id', true));
