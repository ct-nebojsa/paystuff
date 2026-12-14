<template>
    <div class="parameters-wrapper">
        <div class="close-button-wrapper"><button class="close-button"
                @click="this.$emit('close')"><strong>X</strong></button>
        </div>
        <div>
            <h3 style="color: #1e5582; text-align: center; margin-bottom: 10px;">Click on a desired parameter - it will
                be added to Other parameters field</h3>
        </div>
        <div class="letter-group" v-for="group in groupedParameters" :key="group.letter">
            <span class="letter-label">{{ group.letter }}</span>
            <div class="letter-buttons">
                <button class="simple-button" v-for="parameter in group.items" :key="parameter"
                    @click="this.$emit('setparameter', parameter)">{{ parameter }}</button>
            </div>
        </div>
        <hr style="margin: 10px 0 10px 0; opacity: .2;">
        <div>
            <button class="simple-button"
                @click="this.$emit('setparameter', googlepayparams)">GooglePay</button>
        </div>
    </div>
</template>

<script>
export default {
    data() {
        return {
            parameters: [
                "AboAction", "AccessToken", "Account", "AccountId", "AccOwner", "AccType", "AccVerify",
                "AddrCity",
                "AddressAddition", "AddressAddition2", "AddrStreet", "AddrStreet2",
                "AddrStreet3", "AddrStreetNr",
                "ArticleList", "ArticleList1", "Attachment", "AttachmentName", "bdAddressAddition", "bdCity",
                "bdCompanyOrPerson", "bdCountryCode", "bdCustomerId", "bdDateOfBirth", "bdDeviceToken", "bdDistrict",
                "bdEmail", "bdFirstName", "bdLastName", "bdMobileNr", "bdPhone",
                "bdPOBox", "bdSalutation", "bdState", "bdStreet", "bdStreet2", "bdStreetNr", "bdSuffix", "bdTitle", "bdZIP", "Brand", "browserInfo", "Capture", "Card",
                "CardNumber", "CcBrand", "CCCVC", "CCExpiry", "CCNr", "CCNrEnc", "ccStartDate",
                "ChargeAmount", "CHDesc", "CountryCode", "delayedShipment",
                "DtOfSgntr", "DueDate", "Email", "EndDate", "ETIID", "Event", "EventToken", "Expiration", "ExpirationDate", "ExpirationTime",
                "Expiry", "FirstName", "Gender", "Homepage", "IBAN", "industrySpecificTxType", "Interval",
                "InvoiceNr", "Language", "LastName", "MandateID", "MobileNr", "Month", "Name", "OrderId", "PayID",
                "PayType", "Phone", "PhoneAreaCode", "schemeReferenceID", "StartDate", "Type"
            ],
            googlepayparams: 'PayType=GooglePay&GooglePayMethod=TOKENIZED_CARD&TOKENIZED_CARD=yes&ECI=05&TokenECIOriginal=05&ccFraud=ignore&CCExpiry=202801&vbv=no&CCNr=4300029510000001&RTF=C&CAVV=kAMACEJBakKSOSzNLnxNiZeBQnf+&CCBrand=VISA',
        }
    },
    computed: {
        groupedParameters() {
            const groups = {}
            for (const parameter of this.parameters) {
                const letter = parameter[0].toUpperCase()
                ;(groups[letter] ||= []).push(parameter)
            }
            return Object.keys(groups).sort().map(letter => ({ letter, items: groups[letter] }))
        },
    },
    emits: ['close', 'setparameter']
}
</script>

<style scoped>
.parameters-wrapper {
    position: fixed;
    background-color: white;
    padding: 10px;
    width: 800px;
    max-width: 90vw;
    max-height: 80vh;
    overflow-y: auto;
    top: 10%;
    left: 50%;
    transform: translateX(-50%);
    border: solid;
    border-width: 1px;
    border-color: #1e5582;
    border-radius: 10px;
    z-index: 1000;
}

.letter-group {
    display: flex;
    align-items: baseline;
    gap: 8px;
    padding: 3px 0;
    border-bottom: 1px solid rgba(30, 85, 130, 0.08);
}

.letter-label {
    flex: 0 0 18px;
    font-weight: 700;
    font-size: 13px;
    color: #1e5582;
}

.letter-buttons {
    display: flex;
    flex-wrap: wrap;
}

.simple-button {
    background-color: #a5f729;
    border: none;
    border-radius: 5px;
    margin-right: 5px;
    padding: 3px 6px;
    margin-top: 2px;
    font-size: 11px;
    color: #1e5582;
}

.simple-button:hover {
    cursor: pointer;
    text-decoration: underline;
}

.close-button-wrapper {
    margin: 5px 0;
    display: flex;
    justify-items: right;
    text-align: right;
    justify-content: right;
}

.close-button {
    width: 20px;
    height: 20px;
    border-radius: 50px;
    background-color: #1e5582;
    padding: 5px;
    color: white;
    display: flex;
    border: none;
    align-items: center;
    cursor: pointer;
}
</style>