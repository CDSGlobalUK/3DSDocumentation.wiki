```csharp
    public enum PaymentMethods
    {
        /// <summary>
        /// One off credit card payment
        /// </summary>
        CC,
        /// <summary>
        /// One off credit card payment that has been tokenised
        /// </summary>
        CCT,
        /// <summary>
        /// Direct Debit payment
        /// </summary>
        DD,
        /// <summary>
        /// Free
        /// </summary>
        FR,
        /// <summary>
        /// Continuous credit card payments
        /// </summary>
        CCC,
        /// <summary>
        /// Continuous credit card payments that have been tokenised
        /// </summary>
        CCCT,
        /// <summary>
        /// PayPal payments
        /// </summary>
        PAYPAL,
        /// <summary>
        /// Cheque base payments, ie orders that have been paid elsewhere
        /// </summary>
        CHECK,
        /// <summary>
        /// The np
        /// </summary>
        NP,
        /// <summary>
        /// Invoice to be sent to the customer
        /// </summary>
        BillMe,

        /// <summary>
        /// If using a custom payment method, select this entry and populate the OtherPaymentMethodField
        /// </summary>
        Other
    }