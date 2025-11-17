PeerProof  PeertoPeer Tutoring Platform

 A decentralized tutoring platform built on blockchain that connects tutors and students with transparent reputation systems and automated payment distribution based on student feedback and learning outcomes. Every tutoring session is recorded onchain with immutable ratings and earnings.

 Overview

PeerProof transforms education by creating a trustless tutoring marketplace where tutors build verifiable onchain reputations and earn payments tied directly to learning outcomes. Students can confidently hire tutors with proven track records, tutors earn fair compensation based on quality, and all transactions are transparent and auditable on the blockchain.

 Features

 Transparent Reputation System: Tutors earn immutable reputation scores based on aggregated student ratings (15 scale)
 Automated Payment Distribution: Payments automatically calculated and distributed based on session rate, student rating, and platform fees
 Learning Outcome Tracking: Platform tracks session count, average ratings, and progress metrics for each tutorstudent pair
 Fair Earnings Model: Tutors with higher ratings earn more per session through rating multipliers
 Session Management: Book, track, and complete tutoring sessions with automatic fund deduction and balance management
 RoleBased Access: Distinct permissions for tutors (earn), students (book and rate), and contract owner (admin)
 OnChain Audit Trail: Every session, rating, and payment recorded immutably on blockchain
 RealTime Analytics: Query tutor reputation, student balances, session history, and payment pools instantly
 No Intermediaries: Direct peertopeer connections with smart contract automation eliminating middlemen

 Getting Started

 Prerequisites
 Clarinet CLI installed
 Stacks blockchain knowledge
 STX tokens for contract deployment and transactions

 Installation

bash
 Clone and navigate to project
git clone <repositoryurl
cd peerproof

 Run Clarinet check
clarinet check

 Run contract tests
clarinet test


 Smart Contract Functions

 Tutor Management

registertutor(tutorname: string)

 Register as a tutor on the platform
 Parameters: Display name (max 50 characters)
 Returns: ok true or ERRTUTOREXISTS if already registered
 Initial reputation score: 0, becomes nonzero after first rating


deactivatetutor()

 Temporarily deactivate your tutor account
 Existing ratings remain onchainnew sessions cannot be booked
 Returns: ok true or ERRTUTORNOTFOUND


reactivatetutor()

 Reactivate a deactivated tutor account
 Returns: ok true or ERRTUTORNOTFOUND


 Student Management

registerstudent(studentname: string, initialdeposit: uint)

 Register as a student and deposit initial STX funds
 Parameters: Display name (max 50 characters), initial deposit amount in microstacks
 Returns: ok true or error
 Minimum deposit: 1 microstack
 Errors: ERRINVALIDAMOUNT, ERRSTUDENTEXISTS


depositfunds(amount: uint)

 Add additional STX funds to student wallet
 Parameters: Amount to deposit in microstacks
 Returns: ok true or ERRINVALIDAMOUNT


 Session Management

createsession(tutorprincipal: principal, sessionrate: uint)

 Book a tutoring session with specified rate
 Parameters: Tutor's principal address, hourly/session rate in microstacks
 Returns: ok sessionid (unique identifier) or error
 Automatically deducts sessionrate from student's wallet balance
 Errors: ERRINSUFFICIENTBALANCE, ERRTUTORNOTFOUND, ERRINVALIDAMOUNT


completesession(sessionid: uint)

 Mark session as completed (tutor only)
 Parameters: Session ID from createsession
 Returns: ok true or error
 Status changes to "completed", enabling student rating submission
 Errors: ERRUNAUTHORIZED, ERRSESSIONNOTFOUND


 Rating & Reputation

submitrating(tutorprincipal: principal, sessionid: uint, ratingscore: uint, feedback: string)

 Rate tutor after session completion (student only)
 Parameters: Tutor address, session ID, rating (15), written feedback (max 200 characters)
 Returns: ok true or error
 Automatically updates tutor's reputation score with new rating average
 Updates learning outcomes tracking for tutorstudent pair
 Errors: ERRINVALIDRATING (must be 15), ERRALREADYRATED, ERRSESSIONNOTCOMPLETED, ERRUNAUTHORIZED


 Payment Distribution

distributepayment(tutorprincipal: principal, sessionid: uint, sessionrate: uint)

 Distribute earned payment to tutor based on session quality
 Parameters: Tutor address, session ID, original session rate
 Returns: ok true or error
 Payment Calculation: tutorpayment = sessionrate × (1  platformfee%)
 Final payment = tutorpayment × (studentrating / 5)
 Platform fee: 5% per session
 Example: $100 session with 5star rating = $100 × 0.95 × (5/5) = $95 to tutor, $5 platform fee
 Errors: ERRTUTORNOTFOUND, ERRSESSIONNOTCOMPLETED


 ReadOnly Functions

gettutorinfo(tutorprincipal: principal)

 Returns: Tutor name, reputation score, total sessions completed, total students helped, active status, join date


getstudentinfo(studentprincipal: principal)

 Returns: Student name, wallet balance, sessions attended, join date


getsessioninfo(sessionid: uint)

 Returns: Tutor principal, student principal, session rate, status, start time, completion time


getsessionrating(tutorprincipal: principal, sessionid: uint)

 Returns: Rating score (15), written feedback, ratedby principal
 Returns null if session not yet rated


getlearningoutcome(tutorprincipal: principal, studentprincipal: principal)

 Returns: Progress score, session count with this tutor, average rating from this student


getpendingpayment(tutorprincipal: principal)

 Returns: Amount pending for tutor, last updated block


gettotalsessions()

 Returns: Total sessions created on platform (global counter)


gettotalplatformfees()

 Returns: Total accumulated platform fees across all sessions


 Error Codes

 Code  Name  Description

 u1  ERRUNAUTHORIZED  Caller lacks required permissions
 u2  ERRINVALIDAMOUNT  Invalid or zero amount
 u3  ERRTUTORNOTFOUND  Tutor doesn't exist or inactive
 u4  ERRSTUDENTNOTFOUND  Student doesn't exist
 u5  ERRSESSIONNOTFOUND  Session doesn't exist
 u6  ERRINVALIDRATING  Rating outside 15 range
 u7  ERRSESSIONNOTCOMPLETED  Session not completed yet
 u8  ERRALREADYRATED  Session already rated
 u9  ERRINSUFFICIENTBALANCE  Student wallet doesn't have enough funds
 u10  ERRTUTOREXISTS  Tutor already registered
 u11  ERRSTUDENTEXISTS  Student already registered


 Payment Model

PeerProof uses a qualitybased payment distribution system:


Platform Fee: 5% (retained by contract)
Tutor Payment = (Session Rate  Platform Fee) × (Student Rating / 5)


Examples:

 $100 session, 5star rating: $100 × 0.95 × 1.0 = $95 earned
 $100 session, 4star rating: $100 × 0.95 × 0.8 = $76 earned
 $100 session, 3star rating: $100 × 0.95 × 0.6 = $57 earned
 $100 session, 2star rating: $100 × 0.95 × 0.4 = $38 earned
 $100 session, 1star rating: $100 × 0.95 × 0.2 = $19 earned


Higher ratings directly translate to higher earnings, incentivizing tutors to deliver quality education.

 Reputation System

Tutors build reputation through aggregated ratings:


Reputation Score = Average of all session ratings received
Range: 1.0  5.0


Reputation Tiers:

 4.55.0: Elite Tutor (highest earning potential)
 4.04.5: Experienced Tutor (strong earnings)
 3.54.0: Established Tutor (moderate earnings)
 3.03.5: Growing Tutor (building reputation)
 Below 3.0: New Tutor (building initial reputation)


Tutors with higher reputation scores attract more students and earn more per session.

 Usage Example


1. Tutor registers on platform
(contractcall? .peerproof registertutor "Alice (Math Expert)")

2. Student registers and deposits funds
(contractcall? .peerproof registerstudent "Bob" u10000000)

3. Student creates session (books tutor)
(contractcall? .peerproof createsession 'TUTOR_ADDRESS u100000)

4. Tutor completes session after one hour
(contractcall? .peerproof completesession u1)

5. Student submits rating after session
(contractcall? .peerproof submitrating 'TUTOR_ADDRESS u1 u5 "Excellent explanation!")

6. Distribute payment (can be called by anyone)
(contractcall? .peerproof distributepayment 'TUTOR_ADDRESS u1 u100000)

7. Query tutor reputation
(contractcall? .peerproof gettutorinfo 'TUTOR_ADDRESS)

8. Query tutor earnings
(contractcall? .peerproof getpendingpayment 'TUTOR_ADDRESS)


 Architecture

The contract uses a mapbased architecture:

 tutors: Maps tutor principals to profile, reputation, session count
 students: Maps student principals to profile, wallet balance, session history
 sessions: Maps session IDs to session details and status
 sessionratings: Maps (tutor, session) pairs to ratings and feedback
 learningoutcomes: Maps (tutor, student) pairs to progress metrics
 paymentpool: Maps tutor principals to pending payment amounts
 Global counters: sessioncounter for unique session IDs, totalplatformfees for fee tracking


 Security Considerations

 Rolebased access ensures only tutors can complete sessions, only students can rate and book
 Reputation scores based on aggregated ratings prevent manipulation by single ratings
 Platform fee mechanism ensures system sustainability
 Payment distribution requires completed session and student rating, preventing fraud
 All onchain state changes are permanent and auditable
 Student balance verified before session creation to prevent overspending


 Deployment

shellscript
 Run Clarinet check (must pass with zero errors/warnings)
clarinet check

 Deploy to testnet
clarinet console testnet

 Deploy to mainnet
clarinet deploy mainnet


 Testing

shellscript
clarinet test


All contract functions tested for:

 Rolebased access control and authorization
 Session lifecycle and status transitions
 Rating validation (15 scale) and reputation updates
 Payment calculations with fee splitting and multipliers
 Learning outcome tracking across multiple sessions
 Error handling for edge cases and invalid inputs


 Use Cases

 Individualized Learning: Students hire specialized tutors with proven track records
 Gig Economy: Tutors earn income based on teaching quality, not time alone
 Credential Verification: Educational institutions verify student tutoring hours
 Test Preparation: Students prepare for exams with highlyrated tutors
 Language Learning: Global access to native speakers with reputation verification
 Professional Development: Corporate training with outcomesbased payment


 License

MIT

 Support

For issues, questions, or contributions, please open an issue or submit a pull request to the repository.