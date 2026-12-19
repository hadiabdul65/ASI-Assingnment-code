Appendix A – Complete source code listing
All code of the NetBeans/Maven project LHMSystem is listed below. Main code is in src/main/java/lhm, test code in src/test/java/lhm.
A.0 pom.xml
<project xmlns="http://maven.apache.org/POM/4.0.0"
         xmlns:xsi="http://www.w3.org/2001/XMLSchema-instance"
         xsi:schemaLocation="http://maven.apache.org/POM/4.0.0 http://maven.apache.org/xsd/maven-4.0.0.xsd">
    <modelVersion>4.0.0</modelVersion>
    <groupId>lhm</groupId>
    <artifactId>LHMSystem</artifactId>
    <version>1.0</version>
    <packaging>jar</packaging>
    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
    </properties>
    <dependencies>
        <dependency>
            <groupId>org.junit.jupiter</groupId>
            <artifactId>junit-jupiter</artifactId>
            <version>5.10.2</version>
            <scope>test</scope>
        </dependency>
    </dependencies>
    <build>
        <plugins>
            <plugin>
                <groupId>org.apache.maven.plugins</groupId>
                <artifactId>maven-surefire-plugin</artifactId>
                <version>3.2.5</version>
            </plugin>
        </plugins>
    </build>
</project>

A.1 Main source code – src/main/java/lhm
OclViolationException.java
package lhm;
 
/** Thrown when an OCL pre-condition, post-condition or invariant is violated. */
public class OclViolationException extends RuntimeException {
    public OclViolationException(String message) {
        super(message);
    }
}

Ocl.java
package lhm;
 
/** Small helper that turns OCL pre / post / inv statements into runtime checks. */
public final class Ocl {
    private Ocl() { }
 
    public static void pre(boolean condition, String rule) {
        if (!condition) throw new OclViolationException("PRE-CONDITION violated: " + rule);
    }
 
    public static void post(boolean condition, String rule) {
        if (!condition) throw new OclViolationException("POST-CONDITION violated: " + rule);
    }
 
    public static void inv(boolean condition, String rule) {
        if (!condition) throw new OclViolationException("INVARIANT violated: " + rule);
    }
}

AppointmentStatus.java
package lhm;
public enum AppointmentStatus { PENDING, CONFIRMED, CANCELLED }

CourseStatus.java
package lhm;
public enum CourseStatus { PLANNED, ACTIVE, SUSPENDED, CANCELLED, COMPLETED }

PrescriptionStatus.java
package lhm;
public enum PrescriptionStatus { ACTIVE, SUSPENDED, CANCELLED }

Channel.java
package lhm;
public enum Channel { WALK_IN, ONLINE }

NotificationType.java
package lhm;
public enum NotificationType { APPOINTMENT, TREATMENT_UPDATE, PRESCRIPTION }

Person.java
package lhm;
 
import java.time.LocalDate;
 
/** Abstract superclass of Patient and Practitioner (abstraction + inheritance). */
public abstract class Person {
    private final String name;
    private final LocalDate dateOfBirth;
    private String contactDetails;
 
    protected Person(String name, LocalDate dateOfBirth, String contactDetails) {
        Ocl.pre(name != null && !name.isBlank(), "Person.name must not be blank");
        Ocl.pre(dateOfBirth != null && !dateOfBirth.isAfter(LocalDate.now()),
                "Person.dateOfBirth must not be in the future");
        this.name = name;
        this.dateOfBirth = dateOfBirth;
        this.contactDetails = contactDetails;
    }
 
    public String getName() { return name; }
    public LocalDate getDateOfBirth() { return dateOfBirth; }
    public String getContactDetails() { return contactDetails; }
    protected void setContactDetails(String contactDetails) { this.contactDetails = contactDetails; }
 
    /** Polymorphic operation implemented by each subclass. */
    public abstract String role();
 
    @Override
    public String toString() { return role() + " " + name; }
}

Patient.java
package lhm;
 
import java.time.LocalDate;
 
public class Patient extends Person {
    private final String patientId;
    private String insuranceNo;
    private final MedicalRecord record;   // composition: record cannot outlive the patient
 
    public Patient(String patientId, String name, LocalDate dob, String contact, String insuranceNo) {
        super(name, dob, contact);
        Ocl.pre(patientId != null && !patientId.isBlank(), "Patient.patientId must not be blank");
        this.patientId = patientId;
        this.insuranceNo = insuranceNo;
        this.record = new MedicalRecord("MR-" + patientId);
    }
 
    public String getPatientId() { return patientId; }
    public String getInsuranceNo() { return insuranceNo; }
    public MedicalRecord getMedicalRecord() { return record; }
    public MedicalRecord getFullHistory() { return record; }
 
    public void updateDetails(String contact, String insuranceNo) {
        setContactDetails(contact);
        this.insuranceNo = insuranceNo;
    }
 
    @Override
    public String role() { return "Patient"; }
}

Practitioner.java
package lhm;
 
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.HashSet;
import java.util.Set;
 
public abstract class Practitioner extends Person {
    private final String staffId;
    private final String specialism;
    private final Set<LocalDateTime> bookedSlots = new HashSet<>();
 
    protected Practitioner(String staffId, String name, LocalDate dob, String contact, String specialism) {
        super(name, dob, contact);
        Ocl.pre(staffId != null && !staffId.isBlank(), "Practitioner.staffId must not be blank");
        Ocl.pre(specialism != null && !specialism.isBlank(), "Practitioner.specialism must not be blank");
        this.staffId = staffId;
        this.specialism = specialism;
    }
 
    public String getStaffId() { return staffId; }
    public String getSpecialism() { return specialism; }
 
    public boolean isAvailable(LocalDateTime dt) { return !bookedSlots.contains(dt); }
 
    public void book(LocalDateTime dt) {
        Ocl.pre(isAvailable(dt), "Practitioner.book: slot must be free");
        bookedSlots.add(dt);
        Ocl.post(!isAvailable(dt), "Practitioner.book: slot is now taken");
    }
 
    public void suspendPrescription(Prescription p) { p.suspend(); }
    public void cancelPrescription(Prescription p) { p.cancel(); }
}

Surgeon.java
package lhm;
 
import java.time.LocalDate;
 
public class Surgeon extends Practitioner {
    public Surgeon(String staffId, String name, LocalDate dob, String contact, String specialism) {
        super(staffId, name, dob, contact, specialism);
    }
 
    public String performOperation(Operation op) {
        return getName() + " performs " + op.getDescription() + " in " + op.getTheatre();
    }
 
    @Override
    public String role() { return "Surgeon"; }
}

Consultant.java
package lhm;
 
import java.time.LocalDate;
 
public class Consultant extends Practitioner {
    public Consultant(String staffId, String name, LocalDate dob, String contact, String specialism) {
        super(staffId, name, dob, contact, specialism);
    }
 
    public String conduct(Consultation c) {
        return getName() + " conducts " + c.getDescription() + " (" + c.getDurationMins() + " min)";
    }
 
    @Override
    public String role() { return "Consultant"; }
}

Allergy.java
package lhm;
 
public class Allergy {
    private final String substance;
    private final String severity;
 
    public Allergy(String substance, String severity) {
        Ocl.pre(substance != null && !substance.isBlank(), "Allergy.substance must not be blank");
        this.substance = substance;
        this.severity = severity;
    }
 
    public String getSubstance() { return substance; }
    public String getSeverity() { return severity; }
 
    public boolean conflictsWith(TreatmentItem item) {
        return item.involvesSubstance(substance);
    }
}

MedicalRecord.java
package lhm;
 
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
import java.util.Map;
import java.util.TreeMap;
import java.util.stream.Collectors;
 
public class MedicalRecord {
 
    /** One line of patient history. */
    public static class HistoryEntry {
        private final String category;
        private final LocalDate date;
        private final String text;
 
        public HistoryEntry(String category, LocalDate date, String text) {
            this.category = category;
            this.date = date;
            this.text = text;
        }
        public String getCategory() { return category; }
        public LocalDate getDate() { return date; }
        public String getText() { return text; }
    }
 
    private final String recordId;
    private final List<Allergy> allergies = new ArrayList<>();       // composition 0..*
    private final List<HistoryEntry> entries = new ArrayList<>();
    private boolean complete = true;                                 // false when legacy system unavailable (E1)
 
    public MedicalRecord(String recordId) { this.recordId = recordId; }
 
    public String getRecordId() { return recordId; }
    public boolean isComplete() { return complete; }
    public void markIncomplete() { this.complete = false; }
    public List<Allergy> getAllergies() { return Collections.unmodifiableList(allergies); }
 
    public void addAllergy(Allergy a) {
        Ocl.pre(a != null, "MedicalRecord.addAllergy: allergy must not be null");
        allergies.add(a);
    }
 
    public void addEntry(String category, LocalDate date, String text) {
        Ocl.pre(category != null && date != null && text != null, "MedicalRecord.addEntry: all fields required");
        int before = entries.size();
        entries.add(new HistoryEntry(category, date, text));
        Ocl.post(entries.size() == before + 1, "MedicalRecord.addEntry: entries grows by one");
    }
 
    /** category == null returns every category. */
    public List<HistoryEntry> getEntries(String category, LocalDate from, LocalDate to) {
        return entries.stream()
                .filter(e -> category == null || e.getCategory().equalsIgnoreCase(category))
                .filter(e -> !e.getDate().isBefore(from) && !e.getDate().isAfter(to))
                .collect(Collectors.toList());
    }
 
    /** OCL: self.allergies->exists(a | a.conflictsWith(item)) */
    public boolean hasConflict(TreatmentItem item) {
        return allergies.stream().anyMatch(a -> a.conflictsWith(item));
    }
 
    public String printHistory() {
        StringBuilder sb = new StringBuilder("Medical history " + recordId
                + (complete ? "" : " [INCOMPLETE - confirm allergies manually]") + "\n");
        Map<String, List<HistoryEntry>> byCategory = new TreeMap<>();
        for (HistoryEntry e : entries) {
            byCategory.computeIfAbsent(e.getCategory(), k -> new ArrayList<>()).add(e);
        }
        for (Map.Entry<String, List<HistoryEntry>> g : byCategory.entrySet()) {
            sb.append("  ").append(g.getKey()).append(":\n");
            for (HistoryEntry e : g.getValue()) {
                sb.append("    ").append(e.getDate()).append(" - ").append(e.getText()).append("\n");
            }
        }
        return sb.toString();
    }
}

TreatmentItem.java
package lhm;
 
public abstract class TreatmentItem {
    private final String itemId;
    private final String description;
    private final double baseCost;
 
    protected TreatmentItem(String itemId, String description, double baseCost) {
        Ocl.pre(itemId != null && !itemId.isBlank(), "TreatmentItem.itemId must not be blank");
        Ocl.pre(description != null && !description.isBlank(), "TreatmentItem.description must not be blank");
        Ocl.pre(baseCost >= 0, "TreatmentItem.baseCost >= 0");
        this.itemId = itemId;
        this.description = description;
        this.baseCost = baseCost;
    }
 
    public String getItemId() { return itemId; }
    public String getDescription() { return description; }
    public double getBaseCost() { return baseCost; }
 
    /** Overridden by subclasses: this is the polymorphic pricing hook. */
    public double getCost() { return baseCost; }
 
    /** Category used to group medical history and to look up insurance surcharge rates. */
    public abstract String category();
 
    /** Used by allergy checking. Subclasses may widen this (e.g. Medicine checks the active ingredient). */
    public boolean involvesSubstance(String substance) {
        return description.toLowerCase().contains(substance.toLowerCase());
    }
}

Operation.java
package lhm;
 
public class Operation extends TreatmentItem {
    private final String theatre;
    private final double theatreFee;
 
    public Operation(String itemId, String description, double baseCost, String theatre, double theatreFee) {
        super(itemId, description, baseCost);
        Ocl.pre(theatreFee >= 0, "Operation.theatreFee >= 0");
        this.theatre = theatre;
        this.theatreFee = theatreFee;
    }
 
    public String getTheatre() { return theatre; }
 
    @Override public double getCost() { return getBaseCost() + theatreFee; }
    @Override public String category() { return "Operation"; }
}

Vaccination.java
package lhm;
 
public class Vaccination extends TreatmentItem {
    private final String batchNo;
 
    public Vaccination(String itemId, String description, double baseCost, String batchNo) {
        super(itemId, description, baseCost);
        this.batchNo = batchNo;
    }
 
    public String getBatchNo() { return batchNo; }
    @Override public String category() { return "Vaccination"; }
}

Consultation.java
package lhm;
 
public class Consultation extends TreatmentItem {
    private final int durationMins;
 
    public Consultation(String itemId, String description, double baseCost, int durationMins) {
        super(itemId, description, baseCost);
        Ocl.pre(durationMins > 0, "Consultation.durationMins > 0");
        this.durationMins = durationMins;
    }
 
    public int getDurationMins() { return durationMins; }
 
    /** Charged per started 30 minutes. */
    @Override public double getCost() { return getBaseCost() * Math.ceil(durationMins / 30.0); }
    @Override public String category() { return "Consultation"; }
}

CheckUp.java
package lhm;
 
public class CheckUp extends TreatmentItem {
    private final String checkType;
 
    public CheckUp(String itemId, String description, double baseCost, String checkType) {
        super(itemId, description, baseCost);
        this.checkType = checkType;
    }
 
    public String getCheckType() { return checkType; }
    @Override public String category() { return "CheckUp"; }
}

Medicine.java
package lhm;
 
public class Medicine extends TreatmentItem {
    private final String dosage;
    private final String form;
    private final String activeIngredient;
    private final int quantity;
 
    public Medicine(String itemId, String description, double baseCost,
                    String dosage, String form, String activeIngredient, int quantity) {
        super(itemId, description, baseCost);
        Ocl.pre(quantity >= 1, "Medicine.quantity >= 1");
        this.dosage = dosage;
        this.form = form;
        this.activeIngredient = activeIngredient;
        this.quantity = quantity;
    }
 
    public String getDosage() { return dosage; }
    public String getForm() { return form; }
 
    @Override public double getCost() { return getBaseCost() * quantity; }
    @Override public String category() { return "Medicine"; }
 
    @Override
    public boolean involvesSubstance(String substance) {
        return super.involvesSubstance(substance)
                || (activeIngredient != null && activeIngredient.equalsIgnoreCase(substance));
    }
}

ClinicalReport.java
package lhm;
 
public class ClinicalReport extends TreatmentItem {
    private final String documentRef;
 
    public ClinicalReport(String itemId, String description, double baseCost, String documentRef) {
        super(itemId, description, baseCost);
        this.documentRef = documentRef;
    }
 
    public String getDocumentRef() { return documentRef; }
    @Override public String category() { return "ClinicalReport"; }
}

Prescription.java
package lhm;
 
public class Prescription extends TreatmentItem {
    private PrescriptionStatus status = PrescriptionStatus.ACTIVE;
 
    public Prescription(String itemId, String description, double baseCost) {
        super(itemId, description, baseCost);
    }
 
    public PrescriptionStatus getStatus() { return status; }
 
    /** OCL: pre: status = ACTIVE   post: status = SUSPENDED */
    public void suspend() {
        Ocl.pre(status == PrescriptionStatus.ACTIVE, "Prescription.suspend: status must be ACTIVE");
        status = PrescriptionStatus.SUSPENDED;
        Ocl.post(status == PrescriptionStatus.SUSPENDED, "Prescription.suspend: status = SUSPENDED");
    }
 
    /** OCL: pre: status <> CANCELLED   post: status = CANCELLED */
    public void cancel() {
        Ocl.pre(status != PrescriptionStatus.CANCELLED, "Prescription.cancel: must not already be CANCELLED");
        status = PrescriptionStatus.CANCELLED;
        Ocl.post(status == PrescriptionStatus.CANCELLED, "Prescription.cancel: status = CANCELLED");
    }
 
    @Override public String category() { return "Prescription"; }
}

RepeatPrescription.java
package lhm;
 
public class RepeatPrescription extends Prescription {
    private final int repeatIntervalDays;
    private int generated = 0;
 
    public RepeatPrescription(String itemId, String description, double baseCost, int repeatIntervalDays) {
        super(itemId, description, baseCost);
        Ocl.pre(repeatIntervalDays > 0, "RepeatPrescription.repeatInterval > 0");
        this.repeatIntervalDays = repeatIntervalDays;
    }
 
    public int getRepeatIntervalDays() { return repeatIntervalDays; }
 
    /** OCL: pre: status = ACTIVE  (a suspended or cancelled prescription must not repeat). */
    public RepeatPrescription generateNext() {
        Ocl.pre(getStatus() == PrescriptionStatus.ACTIVE,
                "RepeatPrescription.generateNext: status must be ACTIVE");
        generated++;
        RepeatPrescription next = new RepeatPrescription(
                getItemId() + "-R" + generated, getDescription(), getBaseCost(), repeatIntervalDays);
        Ocl.post(next.getStatus() == PrescriptionStatus.ACTIVE, "generateNext: new prescription is ACTIVE");
        return next;
    }
}

Appointment.java
package lhm;
 
import java.time.LocalDateTime;
 
public abstract class Appointment {
    private final String appointmentId;
    private final Patient patient;
    private final LocalDateTime dateTime;
    private AppointmentStatus status = AppointmentStatus.PENDING;
 
    protected Appointment(String appointmentId, Patient patient, LocalDateTime dateTime) {
        Ocl.pre(appointmentId != null && !appointmentId.isBlank(), "Appointment.id must not be blank");
        Ocl.pre(patient != null, "Appointment.patient multiplicity is exactly 1");
        Ocl.pre(dateTime != null, "Appointment.dateTime must not be null");
        this.appointmentId = appointmentId;
        this.patient = patient;
        this.dateTime = dateTime;
    }
 
    public String getAppointmentId() { return appointmentId; }
    public Patient getPatient() { return patient; }
    public LocalDateTime getDateTime() { return dateTime; }
    public AppointmentStatus getStatus() { return status; }
 
    /** OCL: pre: status = PENDING  post: status = CONFIRMED */
    public void confirm() {
        Ocl.pre(status == AppointmentStatus.PENDING, "Appointment.confirm: status must be PENDING");
        status = AppointmentStatus.CONFIRMED;
        Ocl.post(status == AppointmentStatus.CONFIRMED, "Appointment.confirm: status = CONFIRMED");
    }
 
    /** OCL: pre: status <> CANCELLED  post: status = CANCELLED */
    public void cancel() {
        Ocl.pre(status != AppointmentStatus.CANCELLED, "Appointment.cancel: already CANCELLED");
        status = AppointmentStatus.CANCELLED;
        Ocl.post(status == AppointmentStatus.CANCELLED, "Appointment.cancel: status = CANCELLED");
    }
 
    public abstract String channel();
}

WalkInAppointment.java
package lhm;
 
import java.time.LocalDateTime;
 
public class WalkInAppointment extends Appointment {
    private final String receptionistId;
 
    public WalkInAppointment(String id, Patient patient, LocalDateTime dt, String receptionistId) {
        super(id, patient, dt);
        this.receptionistId = receptionistId;
    }
 
    public String getReceptionistId() { return receptionistId; }
    @Override public String channel() { return "walk-in"; }
}

OnlineAppointment.java
package lhm;
 
import java.time.LocalDateTime;
 
public class OnlineAppointment extends Appointment {
    private final String bookingRef;
 
    public OnlineAppointment(String id, Patient patient, LocalDateTime dt, String bookingRef) {
        super(id, patient, dt);
        this.bookingRef = bookingRef;
    }
 
    public String getBookingRef() { return bookingRef; }
    @Override public String channel() { return "on-line"; }
}

Insurer.java
package lhm;
 
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
 
public class Insurer {
    private final String insurerName;
    private final List<InsurancePolicy> policies = new ArrayList<>();   // 1 insurer issues 0..* policies
 
    public Insurer(String insurerName) {
        Ocl.pre(insurerName != null && !insurerName.isBlank(), "Insurer.name must not be blank");
        this.insurerName = insurerName;
    }
 
    public String getInsurerName() { return insurerName; }
    public List<InsurancePolicy> getPolicies() { return Collections.unmodifiableList(policies); }
 
    public InsurancePolicy issue(String policyNo, LocalDate validTo) {
        InsurancePolicy p = new InsurancePolicy(policyNo, validTo, this);
        policies.add(p);
        return p;
    }
}

InsurancePolicy.java
package lhm;
 
import java.time.LocalDate;
import java.util.HashMap;
import java.util.List;
import java.util.Map;
 
public class InsurancePolicy {
    private final String policyNo;
    private final LocalDate validTo;
    private final Insurer insurer;                                       // multiplicity: exactly 1
    private final Map<String, Double> surchargeRates = new HashMap<>();  // category -> rate (BR2)
 
    InsurancePolicy(String policyNo, LocalDate validTo, Insurer insurer) {
        Ocl.pre(policyNo != null && !policyNo.isBlank(), "InsurancePolicy.policyNo must not be blank");
        Ocl.pre(validTo != null, "InsurancePolicy.validTo must not be null");
        Ocl.pre(insurer != null, "InsurancePolicy.insurer multiplicity is exactly 1");
        this.policyNo = policyNo;
        this.validTo = validTo;
        this.insurer = insurer;
    }
 
    public String getPolicyNo() { return policyNo; }
    public LocalDate getValidTo() { return validTo; }
    public Insurer getInsurer() { return insurer; }
 
    public void setSurchargeRate(String category, double rate) {
        Ocl.pre(rate >= 0.0 && rate <= 1.0, "surcharge rate must be between 0 and 1");
        surchargeRates.put(category, rate);
    }
 
    public boolean isValidOn(LocalDate date) { return !date.isAfter(validTo); }
 
    /** OCL: post: result >= 0 */
    public double calculateSurcharge(List<TreatmentItem> items) {
        double total = 0;
        for (TreatmentItem i : items) {
            total += i.getCost() * surchargeRates.getOrDefault(i.category(), 0.0);
        }
        Ocl.post(total >= 0, "InsurancePolicy.calculateSurcharge: result >= 0");
        return total;
    }
}

ExternalProvider.java
package lhm;
 
public class ExternalProvider {
    private final String name;
    private final double additionalCharge;
 
    public ExternalProvider(String name, double additionalCharge) {
        Ocl.pre(name != null && !name.isBlank(), "ExternalProvider.name must not be blank");
        Ocl.pre(additionalCharge >= 0, "ExternalProvider.additionalCharge >= 0");
        this.name = name;
        this.additionalCharge = additionalCharge;
    }
 
    public String getName() { return name; }
    public double getAdditionalCharge() { return additionalCharge; }
}

CostEstimate.java
package lhm;
 
import java.util.List;
 
public class CostEstimate {
    private double baseAmount;
    private double surcharges;
    private double externalCharges;
    private boolean agreed;
 
    /**
     * OCL: pre:  items->notEmpty()
     *      post: result = baseAmount + surcharges + externalCharges
     */
    public double calculate(List<TreatmentItem> items, InsurancePolicy policy, List<ExternalProvider> providers) {
        Ocl.pre(items != null && !items.isEmpty(), "CostEstimate.calculate: items->notEmpty()");
        baseAmount = items.stream().mapToDouble(TreatmentItem::getCost).sum();                 // polymorphic getCost()
        surcharges = (policy == null) ? 0 : policy.calculateSurcharge(items);                  // BR2
        externalCharges = providers.stream().mapToDouble(ExternalProvider::getAdditionalCharge).sum(); // BR3
        double total = getTotal();
        Ocl.post(total >= baseAmount, "CostEstimate.calculate: total >= baseAmount");
        return total;
    }
 
    public double getTotal() { return baseAmount + surcharges + externalCharges; }
    public double getBaseAmount() { return baseAmount; }
    public double getSurcharges() { return surcharges; }
    public double getExternalCharges() { return externalCharges; }
    public boolean isAgreed() { return agreed; }
 
    /** OCL: pre: not agreed   post: agreed */
    public void agree() {
        Ocl.pre(!agreed, "CostEstimate.agree: estimate not already agreed");
        agreed = true;
        Ocl.post(agreed, "CostEstimate.agree: agreed = true");
    }
}

TreatmentCourse.java
package lhm;
 
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
 
public class TreatmentCourse {
    public static final double RESTART_FEE = 50.0;   // case study: additional fee to re-start
 
    private final String courseId;
    private final Patient patient;                    // multiplicity 1
    private final Practitioner contactPractitioner;   // multiplicity 1
    private final Appointment appointment;
    private final LocalDate startDate;
    private final List<Practitioner> involved = new ArrayList<>();       // 0..*
    private final List<TreatmentItem> items = new ArrayList<>();         // composition 1..*
    private final List<CostEstimate> estimates = new ArrayList<>();      // composition 1..*
    private final List<ExternalProvider> providers = new ArrayList<>();  // 0..*
    private final List<String> auditLog = new ArrayList<>();
    private InsurancePolicy policy;                                      // 0..1
    private LocalDate endDate;
    private int plannedDuration;
    private CourseStatus status = CourseStatus.PLANNED;
    private double finalCost;
 
    /**
     * OCL: pre: plannedDuration > 0 and not patient.oclIsUndefined() and
     *           not contact.oclIsUndefined() and not appointment.oclIsUndefined()
     */
    public TreatmentCourse(String courseId, Patient patient, Practitioner contact,
                           Appointment appointment, int plannedDuration) {
        Ocl.pre(courseId != null && !courseId.isBlank(), "TreatmentCourse.courseId must not be blank");
        Ocl.pre(patient != null, "TreatmentCourse.patient multiplicity is exactly 1");
        Ocl.pre(contact != null, "TreatmentCourse.contactPractitioner multiplicity is exactly 1");
        Ocl.pre(appointment != null, "UC-01: a course is started by an appointment");
        Ocl.pre(plannedDuration > 0, "TreatmentCourse.plannedDuration > 0 (BR4)");
        this.courseId = courseId;
        this.patient = patient;
        this.contactPractitioner = contact;
        this.appointment = appointment;
        this.plannedDuration = plannedDuration;
        this.startDate = appointment.getDateTime().toLocalDate();
        this.involved.add(contact);
        checkInvariants();
    }
 
    // ---------------------------------------------------------------- invariants
    /**
     * OCL invariants:
     *   inv PositiveDuration:  self.plannedDuration > 0
     *   inv HasContact:        not self.contactPractitioner.oclIsUndefined()
     *   inv ActiveHasItems:    (self.status = ACTIVE or self.status = COMPLETED) implies self.items->size() >= 1
     *   inv ActiveIsAgreed:    self.status = ACTIVE implies self.estimates->last().agreed
     *   inv PolicyMultiplicity: self.insurancePolicy->size() <= 1   (a Java reference is 0..1 by construction)
     */
    private void checkInvariants() {
        Ocl.inv(plannedDuration > 0, "plannedDuration > 0");
        Ocl.inv(contactPractitioner != null, "contactPractitioner is defined");
        Ocl.inv(!(status == CourseStatus.ACTIVE || status == CourseStatus.COMPLETED) || items.size() >= 1,
                "ACTIVE/COMPLETED course has at least one TreatmentItem");
        Ocl.inv(status != CourseStatus.ACTIVE || (!estimates.isEmpty() && currentEstimate().isAgreed()),
                "ACTIVE course has an agreed estimate (BR1)");
    }
 
    // ---------------------------------------------------------------- items
    /**
     * OCL: context TreatmentCourse::addItem(item : TreatmentItem)
     *   pre: self.status = PLANNED or self.status = ACTIVE
     *   pre: not self.patient.medicalRecord.allergies->exists(a | a.conflictsWith(item))   -- BR5
     *   post: self.items->size() = self.items@pre->size() + 1
     *   post: self.items->includes(item)
     */
    public void addItem(TreatmentItem item) {
        Ocl.pre(item != null, "addItem: item must not be null");
        Ocl.pre(status == CourseStatus.PLANNED || status == CourseStatus.ACTIVE,
                "addItem: course must be PLANNED or ACTIVE");
        Ocl.pre(!patient.getMedicalRecord().hasConflict(item),
                "addItem (BR5): allergy conflict - use addItemWithOverride after practitioner review");
        int before = items.size();
        items.add(item);
        Ocl.post(items.size() == before + 1 && items.contains(item), "addItem: items grows by one and includes item");
        checkInvariants();
    }
 
    /** Alternative flow A3: practitioner reviews the conflict and overrides with a recorded justification. */
    public void addItemWithOverride(TreatmentItem item, Practitioner reviewer, String justification) {
        Ocl.pre(item != null, "override: item must not be null");
        Ocl.pre(status == CourseStatus.PLANNED || status == CourseStatus.ACTIVE,
                "override: course must be PLANNED or ACTIVE");
        Ocl.pre(involved.contains(reviewer), "override: reviewer must be involved in the course");
        Ocl.pre(justification != null && !justification.isBlank(), "override: justification required");
        int before = items.size();
        items.add(item);
        auditLog.add("OVERRIDE " + item.getItemId() + " by " + reviewer.getStaffId() + ": " + justification);
        Ocl.post(items.size() == before + 1, "override: items grows by one");
        checkInvariants();
    }
 
    public void involve(Practitioner p) {
        Ocl.pre(p != null, "involve: practitioner must not be null");
        if (!involved.contains(p)) involved.add(p);
    }
 
    public void addProvider(ExternalProvider p) {
        Ocl.pre(p != null, "addProvider: provider must not be null");
        providers.add(p);
        auditLog.add("Referred to " + p.getName());
    }
 
    /** OCL: pre: policy.oclIsUndefined() or policy.validTo >= self.startDate */
    public void setPolicy(InsurancePolicy policy) {
        Ocl.pre(policy == null || policy.isValidOn(startDate), "setPolicy: policy must be valid on the start date");
        this.policy = policy;
    }
 
    // ---------------------------------------------------------------- estimate
    /**
     * OCL: context TreatmentCourse::estimateCost() : CostEstimate
     *   pre:  self.items->notEmpty() and self.status = PLANNED
     *   post: self.estimates->size() = self.estimates@pre->size() + 1
     *   post: result.agreed = false
     */
    public CostEstimate estimateCost() {
        Ocl.pre(!items.isEmpty(), "estimateCost: items->notEmpty()");
        Ocl.pre(status == CourseStatus.PLANNED, "estimateCost: status = PLANNED");
        int before = estimates.size();
        CostEstimate e = new CostEstimate();
        e.calculate(items, policy, providers);
        estimates.add(e);
        Ocl.post(estimates.size() == before + 1 && !e.isAgreed(), "estimateCost: new un-agreed estimate");
        return e;
    }
 
    public CostEstimate currentEstimate() {
        return estimates.isEmpty() ? null : estimates.get(estimates.size() - 1);
    }
 
    /**
     * OCL: context TreatmentCourse::confirmEstimate(accepted : Boolean) : Boolean
     *   pre:  self.status = PLANNED and self.estimates->notEmpty() and self.items->notEmpty()   -- BR1
     *   post: accepted implies (self.status = ACTIVE and self.estimates->last().agreed)
     *   post: not accepted implies self.status = CANCELLED
     */
    public boolean confirmEstimate(boolean accepted) {
        Ocl.pre(status == CourseStatus.PLANNED, "confirmEstimate: status = PLANNED");
        Ocl.pre(!estimates.isEmpty(), "confirmEstimate (BR1): an estimate must exist before it is agreed");
        Ocl.pre(!items.isEmpty(), "confirmEstimate: items->notEmpty()");
        if (accepted) {
            currentEstimate().agree();
            status = CourseStatus.ACTIVE;
            if (appointment.getStatus() == AppointmentStatus.PENDING) appointment.confirm();
        } else {                                   // alternative A6
            status = CourseStatus.CANCELLED;
            if (appointment.getStatus() != AppointmentStatus.CANCELLED) appointment.cancel();
        }
        Ocl.post(accepted ? (status == CourseStatus.ACTIVE && currentEstimate().isAgreed())
                          : status == CourseStatus.CANCELLED, "confirmEstimate: post-condition");
        checkInvariants();
        return accepted;
    }
 
    // ---------------------------------------------------------------- life-cycle
    /** OCL: pre: days > 0 and status <> CANCELLED and status <> COMPLETED   post: plannedDuration = days */
    public void changeDuration(int days) {
        Ocl.pre(days > 0, "changeDuration: days > 0 (BR4)");
        Ocl.pre(status != CourseStatus.CANCELLED && status != CourseStatus.COMPLETED,
                "changeDuration: course must be open");
        plannedDuration = days;
        if (status == CourseStatus.ACTIVE) auditLog.add("Duration changed to " + days + " - revise estimate");
        Ocl.post(plannedDuration == days, "changeDuration: plannedDuration = days");
        checkInvariants();
    }
 
    /** OCL: pre: status = ACTIVE   post: status = SUSPENDED */
    public void suspend() {
        Ocl.pre(status == CourseStatus.ACTIVE, "suspend: status = ACTIVE");
        status = CourseStatus.SUSPENDED;
        Ocl.post(status == CourseStatus.SUSPENDED, "suspend: status = SUSPENDED");
    }
 
    /** OCL: pre: status <> CANCELLED and status <> COMPLETED   post: status = CANCELLED */
    public void cancel() {
        Ocl.pre(status != CourseStatus.CANCELLED && status != CourseStatus.COMPLETED,
                "cancel: course must be open");
        status = CourseStatus.CANCELLED;
        if (appointment.getStatus() != AppointmentStatus.CANCELLED) appointment.cancel();
        Ocl.post(status == CourseStatus.CANCELLED, "cancel: status = CANCELLED");
    }
 
    /** OCL: pre: status = CANCELLED   post: status = PLANNED and result = RESTART_FEE and estimates->isEmpty() */
    public double restart() {
        Ocl.pre(status == CourseStatus.CANCELLED, "restart: status = CANCELLED");
        estimates.clear();                         // a new estimate must be agreed
        status = CourseStatus.PLANNED;
        auditLog.add("Restarted, fee " + RESTART_FEE);
        Ocl.post(status == CourseStatus.PLANNED && estimates.isEmpty(), "restart: status = PLANNED");
        return RESTART_FEE;
    }
 
    /**
     * OCL: context TreatmentCourse::close(cost : Real, date : Date)
     *   pre:  self.status = ACTIVE and cost >= 0 and date >= self.startDate
     *   post: self.status = COMPLETED and self.finalCost = cost and self.endDate = date
     */
    public void close(double cost, LocalDate date) {
        Ocl.pre(status == CourseStatus.ACTIVE, "close: status = ACTIVE");
        Ocl.pre(cost >= 0, "close: cost >= 0");
        Ocl.pre(date != null && !date.isBefore(startDate), "close: date >= startDate");
        this.finalCost = cost;
        this.endDate = date;
        this.status = CourseStatus.COMPLETED;
        Ocl.post(status == CourseStatus.COMPLETED && finalCost == cost && endDate.equals(date),
                "close: post-condition");
        checkInvariants();
    }
 
    /** OCL: post: result = self.items->collect(getCost())->sum()  (polymorphic call) */
    public double calculateTotal() {
        return items.stream().mapToDouble(TreatmentItem::getCost).sum();
    }
 
    // ---------------------------------------------------------------- getters
    public String getCourseId() { return courseId; }
    public Patient getPatient() { return patient; }
    public Practitioner getContactPractitioner() { return contactPractitioner; }
    public Appointment getAppointment() { return appointment; }
    public LocalDate getStartDate() { return startDate; }
    public LocalDate getEndDate() { return endDate; }
    public int getPlannedDuration() { return plannedDuration; }
    public CourseStatus getStatus() { return status; }
    public double getFinalCost() { return finalCost; }
    public InsurancePolicy getPolicy() { return policy; }
    public List<TreatmentItem> getItems() { return Collections.unmodifiableList(items); }
    public List<Practitioner> getInvolved() { return Collections.unmodifiableList(involved); }
    public List<CostEstimate> getEstimates() { return Collections.unmodifiableList(estimates); }
    public List<String> getAuditLog() { return Collections.unmodifiableList(auditLog); }
 
    @Override
    public String toString() {
        return courseId + " | " + patient.getName() + " | " + status + " | "
                + plannedDuration + " days | items=" + items.size();
    }
}

NotificationSender.java
package lhm;
 
public interface NotificationSender {
    void deliver(String to, String subject, String body);
}

Notification.java
package lhm;
 
public abstract class Notification {
    public static final int MAX_ATTEMPTS = 3;   // alternative flow A7
 
    private final String recipient;
    private NotificationSender sender;          // the "bridge"
 
    protected Notification(String recipient, NotificationSender sender) {
        Ocl.pre(recipient != null && !recipient.isBlank(), "Notification.recipient must not be blank");
        Ocl.pre(sender != null, "Notification.sender multiplicity is exactly 1");
        this.recipient = recipient;
        this.sender = sender;
    }
 
    public void setSender(NotificationSender sender) {
        Ocl.pre(sender != null, "setSender: sender must not be null");
        this.sender = sender;
    }
 
    protected abstract String subject();
    protected abstract String buildMessage();
 
    /** Tries up to 3 times (A7). Returns true if delivered, false if all attempts failed. */
    public boolean send() {
        for (int attempt = 1; attempt <= MAX_ATTEMPTS; attempt++) {
            try {
                sender.deliver(recipient, subject(), buildMessage());
                return true;
            } catch (RuntimeException ex) {
                // delivery failed - retry
            }
        }
        return false;
    }
}

AppointmentNotification.java
package lhm;
 
public class AppointmentNotification extends Notification {
    private final Appointment appointment;
 
    public AppointmentNotification(String recipient, NotificationSender sender, Appointment appointment) {
        super(recipient, sender);
        Ocl.pre(appointment != null, "appointment must not be null");
        this.appointment = appointment;
    }
 
    @Override protected String subject() { return "Appointment " + appointment.getStatus(); }
 
    @Override protected String buildMessage() {
        return "Your " + appointment.channel() + " appointment " + appointment.getAppointmentId()
                + " on " + appointment.getDateTime() + " is " + appointment.getStatus() + ".";
    }
}

TreatmentUpdateNotification.java
package lhm;
 
public class TreatmentUpdateNotification extends Notification {
    private final TreatmentCourse course;
 
    public TreatmentUpdateNotification(String recipient, NotificationSender sender, TreatmentCourse course) {
        super(recipient, sender);
        Ocl.pre(course != null, "course must not be null");
        this.course = course;
    }
 
    @Override protected String subject() { return "Treatment course " + course.getCourseId(); }
 
    @Override protected String buildMessage() {
        return "Treatment course " + course.getCourseId() + " is " + course.getStatus()
                + ". Planned duration: " + course.getPlannedDuration() + " days.";
    }
}

PrescriptionNotification.java
package lhm;
 
public class PrescriptionNotification extends Notification {
    private final Prescription prescription;
 
    public PrescriptionNotification(String recipient, NotificationSender sender, Prescription prescription) {
        super(recipient, sender);
        Ocl.pre(prescription != null, "prescription must not be null");
        this.prescription = prescription;
    }
 
    @Override protected String subject() { return "Prescription " + prescription.getStatus(); }
 
    @Override protected String buildMessage() {
        return "Prescription '" + prescription.getDescription() + "' is " + prescription.getStatus()
                + " and available for collection at any surgery.";
    }
}

EmailSender.java
package lhm;
 
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
 
public class EmailSender implements NotificationSender {
    private final String smtpHost;
    private final List<String> sent = new ArrayList<>();
 
    public EmailSender(String smtpHost) { this.smtpHost = smtpHost; }
 
    @Override
    public void deliver(String to, String subject, String body) {
        sent.add("EMAIL(" + smtpHost + ") to=" + to + " | " + subject + " | " + body);
    }
 
    public List<String> getSent() { return Collections.unmodifiableList(sent); }
}

SmsSender.java
package lhm;
 
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
 
public class SmsSender implements NotificationSender {
    private final String gatewayUrl;
    private final List<String> sent = new ArrayList<>();
 
    public SmsSender(String gatewayUrl) { this.gatewayUrl = gatewayUrl; }
 
    @Override
    public void deliver(String to, String subject, String body) {
        sent.add("SMS(" + gatewayUrl + ") to=" + to + " | " + subject + " | " + body);
    }
 
    public List<String> getSent() { return Collections.unmodifiableList(sent); }
}

PushAppSender.java
package lhm;
 
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
 
public class PushAppSender implements NotificationSender {
    private final String appKey;
    private final List<String> sent = new ArrayList<>();
 
    public PushAppSender(String appKey) { this.appKey = appKey; }
 
    @Override
    public void deliver(String to, String subject, String body) {
        sent.add("PUSH(" + appKey + ") to=" + to + " | " + subject + " | " + body);
    }
 
    public List<String> getSent() { return Collections.unmodifiableList(sent); }
}

LHMSystem.java
package lhm;
 
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.HashMap;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
 
/** Facade: the only entry point used by web, mobile and legacy connectors. */
public class LHMSystem {
    private final Map<String, Patient> patients = new LinkedHashMap<>();
    private final Map<String, Practitioner> practitioners = new LinkedHashMap<>();
    private final Map<String, Appointment> appointments = new LinkedHashMap<>();
    private final Map<String, TreatmentCourse> courses = new LinkedHashMap<>();
    private final Map<String, Prescription> prescriptions = new HashMap<>();
    private final Map<String, InsurancePolicy> policies = new HashMap<>();
    private final NotificationSender defaultSender;
    private int patientSeq, appointmentSeq, courseSeq;
 
    public LHMSystem(NotificationSender defaultSender) {
        Ocl.pre(defaultSender != null, "LHMSystem needs a default NotificationSender");
        this.defaultSender = defaultSender;
    }
 
    // ---------------------------------------------------------- administration / seed
    public void addPractitioner(Practitioner p) {
        Ocl.pre(p != null, "practitioner must not be null");
        practitioners.put(p.getStaffId(), p);
    }
 
    public void registerPolicy(InsurancePolicy p) {
        Ocl.pre(p != null, "policy must not be null");
        policies.put(p.getPolicyNo(), p);
    }
 
    // ---------------------------------------------------------- UC-01 operations
    /** Alternative A1. post: patients->size() = patients@pre->size() + 1 */
    public Patient registerPatient(String name, LocalDate dob, String contact, String insuranceNo) {
        int before = patients.size();
        Patient p = new Patient(String.format("P-%03d", ++patientSeq), name, dob, contact, insuranceNo);
        patients.put(p.getPatientId(), p);
        Ocl.post(patients.size() == before + 1, "registerPatient: patients grows by one");
        return p;
    }
 
    /** Step 1. pre: patients->exists(p | p.patientId = patientId) */
    public Appointment requestAppointment(String patientId, Channel channel, LocalDateTime dt) {
        Ocl.pre(patients.containsKey(patientId), "requestAppointment: patient must be registered (see A1)");
        Ocl.pre(channel != null && dt != null, "requestAppointment: channel and dateTime required");
        String id = String.format("A-%03d", ++appointmentSeq);
        Patient p = patients.get(patientId);
        Appointment a = (channel == Channel.WALK_IN)
                ? new WalkInAppointment(id, p, dt, "REC-01")
                : new OnlineAppointment(id, p, dt, "WEB-" + id);
        appointments.put(id, a);
        Ocl.post(a.getStatus() == AppointmentStatus.PENDING, "requestAppointment: status = PENDING");
        return a;
    }
 
    /** Step 4. pre: at least one practitioner of the specialism is available. */
    public Practitioner allocatePractitioner(String specialism, LocalDateTime dt) {
        for (Practitioner p : practitioners.values()) {
            if (p.getSpecialism().equalsIgnoreCase(specialism) && p.isAvailable(dt)) return p;
        }
        throw new OclViolationException("PRE-CONDITION violated: allocatePractitioner - no "
                + specialism + " practitioner available at " + dt + " (alternative A2)");
    }
 
    /** Steps 4-5. Allocates the practitioner, books the slot and creates the course. */
    public TreatmentCourse beginTreatmentCourse(String appointmentId, String specialism, int plannedDuration) {
        Appointment a = appointment(appointmentId);
        Practitioner p = allocatePractitioner(specialism, a.getDateTime());
        p.book(a.getDateTime());
        TreatmentCourse c = new TreatmentCourse(String.format("TC-%03d", ++courseSeq),
                a.getPatient(), p, a, plannedDuration);
        courses.put(c.getCourseId(), c);
        Ocl.post(courses.containsKey(c.getCourseId()) && c.getStatus() == CourseStatus.PLANNED,
                "beginTreatmentCourse: course exists and is PLANNED");
        return c;
    }
 
    /** Step 6. */
    public MedicalRecord getMedicalHistory(String patientId) {
        return patient(patientId).getMedicalRecord();
    }
 
    /** Step 8. true if the item conflicts with an allergy. */
    public boolean checkAllergies(String patientId, TreatmentItem item) {
        return patient(patientId).getMedicalRecord().hasConflict(item);
    }
 
    /** Step 8. */
    public void addTreatmentItem(String courseId, TreatmentItem item) {
        course(courseId).addItem(item);
        if (item instanceof Prescription) prescriptions.put(item.getItemId(), (Prescription) item);
    }
 
    /** Step 9. */
    public CostEstimate estimateCost(String courseId) { return course(courseId).estimateCost(); }
 
    /** Step 10. blank policyNo means self-pay. */
    public void selectPayer(String courseId, String policyNo) {
        TreatmentCourse c = course(courseId);
        if (policyNo == null || policyNo.isBlank()) {
            c.setPolicy(null);
        } else {
            Ocl.pre(policies.containsKey(policyNo), "selectPayer: policy must exist");
            c.setPolicy(policies.get(policyNo));
        }
    }
 
    /** Steps 12-14. Sends a TreatmentUpdateNotification to the patient (Bridge). */
    public boolean confirmEstimate(String courseId, boolean accepted) {
        TreatmentCourse c = course(courseId);
        boolean result = c.confirmEstimate(accepted);
        new TreatmentUpdateNotification(c.getPatient().getContactDetails(), defaultSender, c).send();
        return result;
    }
 
    // ---------------------------------------------------------- other services from the case study
    public void changeDuration(String courseId, int days) { course(courseId).changeDuration(days); }
 
    public void suspendPrescription(String prescId) { prescription(prescId).suspend(); }
    public void cancelPrescription(String prescId) { prescription(prescId).cancel(); }
 
    public void cancelTreatmentCourse(String courseId) { course(courseId).cancel(); }
    public double restartTreatmentCourse(String courseId) { return course(courseId).restart(); }
 
    public void closeTreatmentCourse(String courseId, double finalCost, LocalDate date) {
        course(courseId).close(finalCost, date);
    }
 
    public void referPatient(String courseId, ExternalProvider provider) {
        course(courseId).addProvider(provider);
    }
 
    /** Site manager's full list of treatment courses. */
    public List<TreatmentCourse> listTreatmentCourses() { return new ArrayList<>(courses.values()); }
 
    /** Step 14 (Bridge client). Returns false if all delivery attempts failed (A7). */
    public boolean sendNotification(NotificationType type, String recipient, String courseId,
                                    NotificationSender sender) {
        TreatmentCourse c = course(courseId);
        Notification n;
        switch (type) {
            case APPOINTMENT:
                n = new AppointmentNotification(recipient, sender, c.getAppointment());
                break;
            case TREATMENT_UPDATE:
                n = new TreatmentUpdateNotification(recipient, sender, c);
                break;
            case PRESCRIPTION:
                Prescription rx = c.getItems().stream()
                        .filter(i -> i instanceof Prescription)
                        .map(i -> (Prescription) i).findFirst().orElse(null);
                Ocl.pre(rx != null, "sendNotification: course has a prescription");
                n = new PrescriptionNotification(recipient, sender, rx);
                break;
            default:
                throw new IllegalArgumentException("Unknown type " + type);
        }
        return n.send();
    }
 
    // ---------------------------------------------------------- lookups
    private Patient patient(String id) {
        Ocl.pre(patients.containsKey(id), "unknown patient " + id);
        return patients.get(id);
    }
 
    private Appointment appointment(String id) {
        Ocl.pre(appointments.containsKey(id), "unknown appointment " + id);
        return appointments.get(id);
    }
 
    private TreatmentCourse course(String id) {
        Ocl.pre(courses.containsKey(id), "unknown course " + id);
        return courses.get(id);
    }
 
    private Prescription prescription(String id) {
        Ocl.pre(prescriptions.containsKey(id), "unknown prescription " + id);
        return prescriptions.get(id);
    }
}

SeedData.java
package lhm;
 
import java.time.LocalDate;
 
/** Test / demo data used by Main and by the unit tests. */
public final class SeedData {
    public static final String JOHN = "P-001";   // allergic to penicillin, has history
    public static final String ALICE = "P-002";  // no allergies, insured with POL-1001
    public static final String POLICY = "POL-1001";
 
    private SeedData() { }
 
    public static void load(LHMSystem sys) {
        sys.addPractitioner(new Surgeon("S-001", "Dr Amelia Hart", LocalDate.of(1975, 3, 12),
                "amelia.hart@lhm.example", "Orthopaedics"));
        sys.addPractitioner(new Consultant("C-001", "Dr Raj Patel", LocalDate.of(1980, 7, 1),
                "raj.patel@lhm.example", "Cardiology"));
        sys.addPractitioner(new Consultant("C-002", "Dr Lena Moore", LocalDate.of(1983, 11, 23),
                "lena.moore@lhm.example", "Orthopaedics"));
 
        Insurer insurer = new Insurer("Demo Health Insurance");
        InsurancePolicy policy = insurer.issue(POLICY, LocalDate.of(2030, 12, 31));
        policy.setSurchargeRate("Operation", 0.10);
        policy.setSurchargeRate("Medicine", 0.05);
        sys.registerPolicy(policy);
 
        Patient john = sys.registerPatient("John Smith", LocalDate.of(1990, 5, 20), "john@example.com", POLICY);
        john.getMedicalRecord().addAllergy(new Allergy("penicillin", "severe"));
        john.getMedicalRecord().addEntry("Operation", LocalDate.of(2022, 3, 1), "Appendectomy");
        john.getMedicalRecord().addEntry("Vaccination", LocalDate.of(2023, 9, 15), "Influenza vaccine");
        john.getMedicalRecord().addEntry("Consultation", LocalDate.of(2024, 1, 10), "Knee pain assessment");
 
        sys.registerPatient("Alice Brown", LocalDate.of(1985, 2, 14), "alice@example.com", POLICY);
    }
}

Main.java
package lhm;
 
import java.time.LocalDate;
import java.time.LocalDateTime;
 
public class Main {
    public static void main(String[] args) {
        EmailSender email = new EmailSender("smtp.lhm.example");
        SmsSender sms = new SmsSender("https://sms.lhm.example");
        LHMSystem sys = new LHMSystem(email);
        SeedData.load(sys);
 
        System.out.println("=== UC-01 Begin Treatment Course ===");
        Appointment appt = sys.requestAppointment(SeedData.ALICE, Channel.ONLINE,
                LocalDateTime.of(2026, 12, 10, 9, 0));
        TreatmentCourse course = sys.beginTreatmentCourse(appt.getAppointmentId(), "Orthopaedics", 14);
        System.out.println("Contact practitioner: " + course.getContactPractitioner());
 
        System.out.println(sys.getMedicalHistory(SeedData.ALICE).printHistory());
 
        sys.addTreatmentItem(course.getCourseId(), new Consultation("I-1", "Initial consultation", 100, 45));
        sys.addTreatmentItem(course.getCourseId(),
                new Operation("I-2", "Knee arthroscopy", 1000, "Theatre 2", 200));
        sys.addTreatmentItem(course.getCourseId(),
                new RepeatPrescription("I-3", "Pain relief ibuprofen", 8, 28));
 
        sys.selectPayer(course.getCourseId(), SeedData.POLICY);
        CostEstimate est = sys.estimateCost(course.getCourseId());
        System.out.printf("Estimate: base=%.2f surcharge=%.2f external=%.2f TOTAL=%.2f%n",
                est.getBaseAmount(), est.getSurcharges(), est.getExternalCharges(), est.getTotal());
 
        sys.confirmEstimate(course.getCourseId(), true);
        System.out.println("Course status: " + course.getStatus() + ", appointment: " + appt.getStatus());
 
        System.out.println("\n=== BR5: allergy conflict for John (penicillin) ===");
        Appointment appt2 = sys.requestAppointment(SeedData.JOHN, Channel.WALK_IN,
                LocalDateTime.of(2026, 12, 11, 10, 0));
        TreatmentCourse course2 = sys.beginTreatmentCourse(appt2.getAppointmentId(), "Orthopaedics", 7);
        Medicine amoxicillin = new Medicine("I-9", "Amoxicillin 500mg", 5, "1 tablet", "tablet", "penicillin", 10);
        try {
            sys.addTreatmentItem(course2.getCourseId(), amoxicillin);
        } catch (OclViolationException ex) {
            System.out.println("Blocked: " + ex.getMessage());
        }
        course2.addItemWithOverride(amoxicillin, course2.getContactPractitioner(),
                "No alternative antibiotic; patient consented, allergy team informed");
        System.out.println("Audit log: " + course2.getAuditLog());
 
        System.out.println("\n=== Bridge: same message, different channel ===");
        sys.sendNotification(NotificationType.TREATMENT_UPDATE, "+44 7700 900123", course.getCourseId(), sms);
        sms.getSent().forEach(System.out::println);
        email.getSent().forEach(System.out::println);
 
        System.out.println("\n=== Site manager list ===");
        sys.listTreatmentCourses().forEach(System.out::println);
 
        System.out.println("\n=== Close course ===");
        sys.closeTreatmentCourse(course.getCourseId(), 1480.00, LocalDate.of(2026, 12, 24));
        System.out.println(course + " final cost " + course.getFinalCost());
    }
}

A.2 Test code – src/test/java/lhm
TreatmentCourseTest.java
package lhm;
 
import static org.junit.jupiter.api.Assertions.*;
 
import java.time.LocalDate;
import java.time.LocalDateTime;
import org.junit.jupiter.api.BeforeEach;
import org.junit.jupiter.api.Test;
 
class TreatmentCourseTest {
    private Patient patient;
    private Surgeon surgeon;
    private Appointment appt;
    private TreatmentCourse course;
 
    @BeforeEach
    void setUp() {
        patient = new Patient("P-T1", "Test Patient", LocalDate.of(1985, 1, 1), "t@example.com", "POL-1");
        patient.getMedicalRecord().addAllergy(new Allergy("penicillin", "severe"));
        surgeon = new Surgeon("S-T1", "Dr Test", LocalDate.of(1970, 1, 1), "dr@example.com", "Orthopaedics");
        appt = new OnlineAppointment("A-1", patient, LocalDateTime.of(2026, 12, 10, 9, 0), "WEB-1");
        course = new TreatmentCourse("TC-1", patient, surgeon, appt, 14);
    }
 
    // ---- addItem: pre/post conditions
    @Test
    void addItemIncreasesItemCountByOne() {
        course.addItem(new Vaccination("V1", "Flu vaccine", 20, "B123"));
        assertEquals(1, course.getItems().size());
    }
 
    @Test
    void addItemRejectsNull() {
        assertThrows(OclViolationException.class, () -> course.addItem(null));
    }
 
    @Test
    void allergyConflictBlocksItemBR5() {
        Medicine m = new Medicine("M1", "Amoxicillin 500mg", 10, "1 tablet", "tablet", "penicillin", 2);
        OclViolationException ex = assertThrows(OclViolationException.class, () -> course.addItem(m));
        assertTrue(ex.getMessage().contains("allergy conflict"));
        assertEquals(0, course.getItems().size());
    }
 
    @Test
    void overrideWithJustificationIsAllowedAndLogged() {
        Medicine m = new Medicine("M1", "Amoxicillin 500mg", 10, "1 tablet", "tablet", "penicillin", 2);
        course.addItemWithOverride(m, surgeon, "No alternative, patient consented");
        assertEquals(1, course.getItems().size());
        assertEquals(1, course.getAuditLog().size());
    }
 
    @Test
    void overrideWithoutJustificationIsRejected() {
        Medicine m = new Medicine("M1", "Amoxicillin", 10, "1", "tablet", "penicillin", 1);
        assertThrows(OclViolationException.class, () -> course.addItemWithOverride(m, surgeon, " "));
    }
 
    // ---- estimate and BR1
    @Test
    void estimateIncludesInsuranceSurchargeAndExternalCharges() {
        Insurer insurer = new Insurer("TestCo");
        InsurancePolicy policy = insurer.issue("POL-1", LocalDate.of(2030, 1, 1));
        policy.setSurchargeRate("Operation", 0.10);
        course.setPolicy(policy);
        course.addItem(new Operation("O1", "Knee surgery", 1000, "Theatre 1", 200)); // cost 1200
        course.addProvider(new ExternalProvider("City Hospital", 300));
        CostEstimate e = course.estimateCost();
        assertEquals(1200.0, e.getBaseAmount(), 0.001);
        assertEquals(120.0, e.getSurcharges(), 0.001);
        assertEquals(300.0, e.getExternalCharges(), 0.001);
        assertEquals(1620.0, e.getTotal(), 0.001);
    }
 
    @Test
    void estimateRequiresAtLeastOneItem() {
        assertThrows(OclViolationException.class, () -> course.estimateCost());
    }
 
    @Test
    void cannotConfirmWithoutEstimateBR1() {
        course.addItem(new CheckUp("C1", "General check", 50, "annual"));
        assertThrows(OclViolationException.class, () -> course.confirmEstimate(true));
    }
 
    @Test
    void acceptedEstimateActivatesCourseAndConfirmsAppointment() {
        course.addItem(new CheckUp("C1", "General check", 50, "annual"));
        course.estimateCost();
        assertTrue(course.confirmEstimate(true));
        assertEquals(CourseStatus.ACTIVE, course.getStatus());
        assertTrue(course.currentEstimate().isAgreed());
        assertEquals(AppointmentStatus.CONFIRMED, appt.getStatus());
    }
 
    @Test
    void declinedEstimateCancelsCourseAndAppointmentA6() {
        course.addItem(new CheckUp("C1", "General check", 50, "annual"));
        course.estimateCost();
        course.confirmEstimate(false);
        assertEquals(CourseStatus.CANCELLED, course.getStatus());
        assertEquals(AppointmentStatus.CANCELLED, appt.getStatus());
    }
 
    // ---- duration, boundary values (BR4)
    @Test
    void changeDurationRejectsZeroAndNegative() {
        assertThrows(OclViolationException.class, () -> course.changeDuration(0));
        assertThrows(OclViolationException.class, () -> course.changeDuration(-5));
    }
 
    @Test
    void changeDurationAcceptsBoundaryOfOne() {
        course.changeDuration(1);
        assertEquals(1, course.getPlannedDuration());
    }
 
    @Test
    void constructorRejectsZeroDuration() {
        assertThrows(OclViolationException.class,
                () -> new TreatmentCourse("TC-2", patient, surgeon, appt, 0));
    }
 
    // ---- expired insurance (BR10)
    @Test
    void expiredPolicyIsRejected() {
        InsurancePolicy expired = new Insurer("OldCo").issue("POL-OLD", LocalDate.of(2020, 1, 1));
        assertThrows(OclViolationException.class, () -> course.setPolicy(expired));
    }
 
    // ---- life-cycle: restart, close
    @Test
    void restartOnlyAllowedFromCancelledAndReturnsFee() {
        assertThrows(OclViolationException.class, () -> course.restart());
        course.cancel();
        assertEquals(TreatmentCourse.RESTART_FEE, course.restart(), 0.001);
        assertEquals(CourseStatus.PLANNED, course.getStatus());
    }
 
    @Test
    void closeRecordsFinalCostAndDate() {
        course.addItem(new CheckUp("C1", "General check", 50, "annual"));
        course.estimateCost();
        course.confirmEstimate(true);
        course.close(55.0, LocalDate.of(2026, 12, 20));
        assertEquals(CourseStatus.COMPLETED, course.getStatus());
        assertEquals(55.0, course.getFinalCost(), 0.001);
    }
 
    @Test
    void closeBeforeStartDateIsRejected() {
        course.addItem(new CheckUp("C1", "General check", 50, "annual"));
        course.estimateCost();
        course.confirmEstimate(true);
        assertThrows(OclViolationException.class, () -> course.close(10, LocalDate.of(2026, 12, 1)));
    }
 
    @Test
    void closeRequiresActiveCourse() {
        assertThrows(OclViolationException.class, () -> course.close(10, LocalDate.of(2026, 12, 20)));
    }
 
    // ---- polymorphism
    @Test
    void calculateTotalUsesPolymorphicGetCost() {
        course.addItem(new Consultation("C1", "Consultation", 100, 45));              // 2 x 100 = 200
        course.addItem(new Operation("O1", "Operation", 1000, "Theatre", 200));       // 1200
        course.addItem(new Medicine("M1", "Paracetamol", 2, "1", "tablet", "paracetamol", 10)); // 20
        assertEquals(1420.0, course.calculateTotal(), 0.001);
    }
}

MedicalRecordAndItemsTest.java
package lhm;
 
import static org.junit.jupiter.api.Assertions.*;
 
import java.time.LocalDate;
import java.util.List;
import org.junit.jupiter.api.Test;
 
class MedicalRecordAndItemsTest {
 
    @Test
    void historyCanBeFilteredByCategoryAndInterval() {
        MedicalRecord r = new MedicalRecord("MR-1");
        r.addEntry("Operation", LocalDate.of(2022, 3, 1), "Appendectomy");
        r.addEntry("Operation", LocalDate.of(2024, 6, 1), "Knee surgery");
        r.addEntry("Vaccination", LocalDate.of(2023, 9, 15), "Flu");
        List<MedicalRecord.HistoryEntry> ops =
                r.getEntries("Operation", LocalDate.of(2023, 1, 1), LocalDate.of(2025, 1, 1));
        assertEquals(1, ops.size());
        assertEquals("Knee surgery", ops.get(0).getText());
        assertEquals(3, r.getEntries(null, LocalDate.of(2000, 1, 1), LocalDate.of(2100, 1, 1)).size());
    }
 
    @Test
    void printHistoryGroupsByCategoryAndFlagsIncomplete() {
        MedicalRecord r = new MedicalRecord("MR-2");
        r.addEntry("Vaccination", LocalDate.of(2023, 9, 15), "Flu");
        r.markIncomplete()
