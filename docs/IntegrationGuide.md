# Legal SDK Integration Guide

**Step-by-step guide to integrating Codexxa Legal SDK with case management systems, digital signature providers, and secure storage.**

---

## Table of Contents

1. [Prerequisites](#prerequisites)
2. [Installation](#installation)
3. [Basic Setup](#basic-setup)
4. [Case Management Integration](#case-management-integration)
5. [Digital Signature Integration](#digital-signature-integration)
6. [Secure Storage Integration](#secure-storage-integration)
7. [Bar Association Verification](#bar-association-verification)
8. [Webhook Configuration](#webhook-configuration)
9. [Testing & Compliance](#testing--compliance)

---

## Prerequisites

```bash
# System Requirements
- Python 3.10+
- Secure network environment
- Hardware Security Module (HSM) for key storage
- TLS 1.3 capable infrastructure

# Required Credentials
- Codexxa Legal API Key
- Case management system credentials
- Digital signature provider credentials
- Secure storage credentials
```

---

## Installation

```bash
# Install SDK
pip install legal-sdk

# Install with all integrations
pip install legal-sdk[clio,docusign,aws-kms]

# Install specific integrations
pip install legal-sdk[clio]
pip install legal-sdk[docusign]
```

---

## Basic Setup

### Step 1: Initialize SDK

```python
from legal import LegalSDK, LegalConfig, EncryptionMode, PrivilegeLevel

sdk = LegalSDK(
    api_key="your-api-key",
    server_url="wss://api.codexxa.in/legal",
    config=LegalConfig(
        encryption=EncryptionMode.SIGNAL_PROTOCOL,
        privilege=PrivilegeLevel.ATTORNEY_CLIENT,
        zero_knowledge=True,
        recording_mode="court_admissible",
        data_residency="secure"
    )
)
```

### Step 2: Register Firm

```python
firm = sdk.register_firm(
    name="Your Law Firm",
    bar_registration="BR/2024/12345",
    jurisdiction=["mumbai", "delhi", "bangalore"],
    admin_email="admin@yourfirm.com",
    settings={
        "require_bar_certificate": True,
        "audit_all_sessions": True,
        "retain_recordings_years": 10
    }
)

print(f"Firm ID: {firm.id}")
```

### Step 3: Register Attorney

```python
attorney = sdk.register_attorney(
    firm_id=firm.id,
    email="attorney@yourfirm.com",
    name="John Smith",
    bar_number="MAH/2020/12345",
    jurisdictions=["mumbai", "pune"],
    specializations=["corporate", "litigation"],
    public_key=attorney_public_key  # Generated from HSM
)

print(f"Attorney ID: {attorney.id}")
print(f"Verification Status: {attorney.bar_verified}")
```

---

## Case Management Integration

### Clio Integration

```python
from legal.integrations import ClioConnector

clio = ClioConnector(
    client_id="your-clio-client-id",
    client_secret="your-clio-client-secret",
    redirect_uri="https://yourfirm.com/auth/clio/callback",
    environment="production"  # or "sandbox"
)

# Step 1: OAuth flow
auth_url = clio.get_auth_url()
print(f"Visit: {auth_url}")
code = input("Enter code: ")
tokens = clio.exchange_code(code)

# Step 2: Get matters
matters = clio.get_matters(
    status="open",
    practice_area="Corporate Law"
)

for matter in matters:
    print(f"Matter: {matter.display_number} - {matter.description}")

# Step 3: Create consultation linked to matter
consultation = sdk.create_consultation(
    attorney_id=attorney.id,
    matter_number=matter.id,
    privilege_enabled=True
)

# Step 4: Sync consultation to Clio
clio.create_activity(
    matter_id=matter.id,
    type="Note",
    date=datetime.now(),
    description=f"Video consultation: {consultation.session_id}",
    detail=f"Duration: {consultation.duration_minutes} minutes"
)

# Step 5: Create billing entry
clio.create_time_entry(
    matter_id=matter.id,
    attorney_id=attorney.clio_id,
    date=datetime.now(),
    duration=consultation.duration_minutes,
    description="Video consultation",
    rate=attorney.hourly_rate
)

# Step 6: Upload documents
for document in consultation.documents:
    clio.upload_document(
        matter_id=matter.id,
        filename=document.name,
        file_data=document.content,
        category="Correspondence"
    )
```

### Practice Panther Integration

```python
from legal.integrations import PracticePantherConnector

pp = PracticePantherConnector(
    api_key="your-pp-api-key"
)

# Get clients
clients = pp.get_clients()

# Link consultation to client
consultation = sdk.create_consultation(
    attorney_id=attorney.id,
    client_id=clients[0].id
)

# Sync notes
pp.create_note(
    client_id=clients[0].id,
    content=f"Consultation {consultation.session_id}\n" +
            f"Duration: {consultation.duration_minutes} mins\n" +
            f"Notes: {consultation.summary}"
)
```

### LawVu Integration

```python
from legal.integrations import LawVuConnector

lawvu = LawVuConnector(
    api_key="your-lawvu-api-key",
    environment="production"
)
```

---

## Digital Signature Integration

### DocuSign Integration

```python
from legal.integrations import DocuSignConnector
from legal import SignatureType

docusign = DocuSignConnector(
    account_id="your-docusign-account-id",
    integration_key="your-integration-key",
    user_id="your-docusign-user-id",
    private_key_file="path/to/private-key.pem",
    environment="production"
)

# Step 1: Create envelope with document
envelope = docusign.create_envelope(
    documents=[{
        "document_base64": base64_encode("settlement.pdf"),
        "name": "Settlement Agreement",
        "file_extension": "pdf",
        "document_id": "1"
    }],
    email_subject="Please sign: Settlement Agreement",
    email_blurb="Please review and sign the attached settlement agreement."
)

# Step 2: Add signers
docusign.add_signer(
    envelope_id=envelope.envelope_id,
    signer_email="client@example.com",
    signer_name="Client Name",
    recipient_id="1",
    tabs={
        "sign_here_tabs": [{
            "document_id": "1",
            "page_number": "3",
            "x_position": "100",
            "y_position": "500"
        }],
        "date_signed_tabs": [{
            "document_id": "1",
            "page_number": "3",
            "x_position": "300",
            "y_position": "500"
        }]
    }
)

# Step 3: Add attorney as co-signer
docusign.add_signer(
    envelope_id=envelope.envelope_id,
    signer_email="attorney@lawfirm.com",
    signer_name="Attorney Name",
    recipient_id="2",
    tabs={
        "sign_here_tabs": [{
            "document_id": "1",
            "page_number": "4",
            "x_position": "100",
            "y_position": "500"
        }]
    }
)

# Step 4: Send envelope
docusign.send_envelope(envelope.envelope_id)

# Step 5: Track status
status = docusign.get_envelope_status(envelope.envelope_id)
print(f"Status: {status.status}")
print(f"Client Signed: {status.recipients[0].signed}")
print(f"Attorney Signed: {status.recipients[1].signed}")

# Step 6: Download completed document
if status.status == "completed":
    completed_doc = docusign.download_document(
        envelope_id=envelope.envelope_id,
        document_id="1"
    )
    # Store in secure vault
    vault.store(completed_doc, encryption_key=session_encryption_key)
```

### In-Session e-Signature

```python
# Use SDK's built-in signature capability during consultation
consultation = sdk.create_consultation(
    attorney_id=attorney.id,
    client_id="client@example.com"
)

# Client reviews document during video call
client.review_document(document_id)

# Capture signature
signature = consultation.capture_signature(
    signer="client",
    document_id=document_id,
    signature_type=SignatureType.QUALIFIED_ELECTRONIC,
    method="drawn",  # or "typed", "uploaded"
    visual=True,
    pin_verification="1234"
)

print(f"Signature ID: {signature.signature_id}")
print(f"Certificate: {signature.certificate_id}")
print(f"Timestamp: {signature.timestamp}")
```

---

## Secure Storage Integration

### AWS KMS Integration

```python
from legal.integrations import AWSKMSConnector
import boto3

kms = AWSKMSConnector(
    region="ap-south-1",
    access_key_id="AKIA...",
    secret_access_key="...",
    key_id="alias/legal-master-key"
)

# Step 1: Generate data encryption key
session_keys = kms.generate_session_keys(
    algorithm="AES-256-GCM",
    purpose="consultation"
)

# Step 2: Store session recording with encryption
encrypted_recording = kms.encrypt_and_store(
    key_id=kms.key_id,
    data=recording_bytes,
    material=session_keys.data_key,
    context={
        "consultation_id": consultation.id,
        "attorney_id": attorney.id,
        "client_consent": True
    }
)

# Step 3: Generate evidence bundle
evidence = consultation.generate_evidence_bundle()
kms.store_evidence_bundle(
    evidence=evidence,
    retention_years=10,  # As required for legal
    encryption_key_id=kms.key_id
)

# Step 4: Retrieve for court
def retrieve_for_court(court_case_id, consultation_id):
    # Verify authorization
    if not verify_court_authorization(court_case_id):
        raise UnauthorizedException()

    # Retrieve and decrypt
    evidence = kms.retrieve_evidence(
        consultation_id=consultation_id,
        purpose="court_submission"
    )

    # Generate chain of custody report
    chain = kms.generate_custody_report(evidence)
    return evidence, chain
```

### Azure Key Vault Integration

```python
from legal.integrations import AzureKeyVaultConnector

azure_kv = AzureKeyVaultConnector(
    tenant_id="your-tenant-id",
    client_id="your-client-id",
    client_secret="your-client-secret",
    vault_url="https://your-vault.vault.azure.net/"
)
```

---

## Bar Association Verification

```python
from legal import BarVerifier

# Verify attorney's bar registration
bar_verifier = BarVerifier()

# Verify Indian Bar Council
verification = bar_verifier.verify_indian_bar(
    bar_number="MAH/2020/12345",
    name="John Smith",
    state_bar_council="Maharashtra State Bar Council"
)

if verification.is_valid:
    print(f"Bar Status: {verification.status}")
    print(f"Enrollment Year: {verification.enrollment_year}")
    print(f"Practice Type: {verification.practice_type}")
else:
    print(f"Verification Failed: {verification.error}")

# Periodic re-verification
def annual_bar_verification():
    for attorney in firm.attorneys:
        result = bar_verifier.verify_indian_bar(
            bar_number=attorney.bar_number
        )

        if result.is_valid:
            attorney.update_verification(
                status="verified",
                last_verified=datetime.now(),
                expiry_date=result.expiry_date
            )
        else:
            # Flag for manual review
            create_review_task(
                attorney_id=attorney.id,
                reason="Bar verification failed",
                priority="high"
            )
```

---

## Webhook Configuration

```python
from flask import Flask, request, jsonify
import hmac
import hashlib

app = Flask(__name__)

@app.route("/webhooks/legal", methods=["POST"])
def handle_legal_webhook():
    signature = request.headers.get("X-Codexxa-Signature")
    payload = request.get_data()

    # Verify webhook authenticity
    expected = hmac.new(
        "your-webhook-secret".encode(),
        payload,
        hashlib.sha256
    ).hexdigest()

    if not hmac.compare_digest(signature, expected):
        return jsonify({"error": "Invalid signature"}), 401

    event = request.json
    event_type = event.get("type")
    data = event.get("data")

    if event_type == "consultation.started":
        # Log consultation start
        log_consultation_event(
            consultation_id=data["consultation_id"],
            event="started",
            attorney_id=data["attorney_id"],
            client_id=data["client_id"],
            timestamp=data["timestamp"]
        )

    elif event_type == "consultation.ended":
        # Update case management
        consultation = sdk.get_consultation(data["consultation_id"])

        # Sync to Clio
        clio.create_activity(
            matter_id=consultation.matter_id,
            type="Note",
            description=f"Video consultation - {consultation.duration_minutes} mins",
            detail=consultation.summary
        )

        # Create billing entry
        if consultation.is_billable:
            clio.create_time_entry(
                matter_id=consultation.matter_id,
                duration=consultation.duration_minutes,
                rate=attorney.hourly_rate
            )

        # Generate summary
        summary = consultation.generate_summary()
        clio.upload_document(
            matter_id=consultation.matter_id,
            filename=f"consultation_{consultation.id}_summary.pdf",
            content=summary
        )

    elif event_type == "document.signed":
        # Sync signature to case management
        document = sdk.get_document(data["document_id"])

        clio.upload_document(
            matter_id=document.matter_id,
            filename=document.name,
            content=document.signed_content,
            category="Signed Documents"
        )

        # Notify relevant parties
        send_notification(
            recipients=["attorney@firm.com", "client@email.com"],
            subject="Document Signed",
            body=f"Document {document.name} has been signed"
        )

    elif event_type == "evidence.generated":
        # Store evidence bundle
        evidence = sdk.get_evidence(data["evidence_id"])

        # Store in secure vault
        vault.store_evidence_bundle(
            evidence=evidence,
            retention_years=10
        )

        # Log for audit
        log_evidence_event(
            evidence_id=evidence.id,
            consultation_id=evidence.consultation_id,
            generated_at=evidence.timestamp
        )

    return jsonify({"status": "received"}), 200
```

---

## Testing & Compliance

### Security Testing

```python
# Run security compliance checks
from legal.security import SecurityAuditor

auditor = SecurityAuditor()

def security_audit():
    checks = {
        "encryption_enabled": auditor.verify_encryption(),
        "zero_knowledge": auditor.verify_zero_knowledge(),
        "key_rotation": auditor.check_key_rotation_policy(),
        "audit_logging": auditor.verify_audit_logging(),
        "access_controls": auditor.verify_access_controls(),
        "evidence_hash": auditor.verify_evidence_integrity()
    }

    failed = [k for k, v in checks.items() if not v]

    if failed:
        raise SecurityException(f"Failed checks: {failed}")

    return True

# Run before going live
security_audit()
```

### Attorney-Client Privilege Testing

```python
def test_privilege_protection():
    # Verify server cannot access session content
    session = sdk.create_consultation(
        attorney_id=attorney.id,
        privilege_enabled=True
    )

    # Server metadata should be minimal
    metadata = session.get_server_metadata()
    assert metadata.has_session_id  # Required
    assert not metadata.has_content  # Server doesn't store content
    assert not metadata.has_media_streams  # E2E encrypted

    # Only endpoints have keys
    client_key = session.get_client_public_key()
    attorney_key = session.get_attorney_public_key()

    assert not session.server_has_decryption_key
```

---

## Support

- **Documentation**: docs.codexxa.in/legal
- **Email**: contact@codexxa.in
- **Security Inquiries**: security@codexxa.in
- **GitHub Issues**: github.com/Codexxa-Business-Solution/legal-sdk/issues

---

*Integration Guide v1.0 - Codexxa Business Solutions Pvt Ltd*
