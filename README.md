# PraNiraEstates you 

import json
import os
import urllib.parse
from datetime import date
import streamlit as st

DATA_FILE = "pranira_crm_data.json"

STATUS_OPTIONS = [
    "Lead / Inquiry",
    "Location Sent (Approx)",
    "Visit Scheduled",
    "Visited",
    "Negotiation",
    "Closed",
    "On Hold",
]

DEFAULT_LISTINGS = [
    {
        "property_id": "5375",
        "title": "Income-Generating Homestay & Cardamom Plantation",
        "location": "Kodagu (Coorg), Karnataka",
        "category": "Homestay / Plantation",
        "price": "₹2.75 Crore (Slightly negotiable)",
        "extent": "2.67 Acres (Clear Title, 50 cents commercial conversion)",
        "remarks": (
            "G+2 floors (~4,000 sq.ft), 4 luxury rooms + 1 BHK, 15 KV DG backup, "
            "2 acres cardamom plantation (2nd year yield). "
            "Est. income: ~₹15L resort + ~₹15L cardamom = ~₹30L+/annum."
        ),
        "status": "Lead / Inquiry",
        "clients": [],
    },
    {
        "property_id": "5417",
        "title": "Falls-Attached Plantation",
        "location": "Mudigere, Chikkamagaluru District",
        "category": "Plantation / Retreat",
        "price": "₹2 Crore (Negotiable)",
        "extent": "3 Acres",
        "remarks": (
            "~65 km from Chikkamagaluru city. Tar road approach in front; "
            "natural waterfall and flowing stream attached at back. Scenic hill views."
        ),
        "status": "Lead / Inquiry",
        "clients": [],
    },
    {
        "property_id": "6803",
        "title": "Mixed Plantation with Stream",
        "location": "Ujire (toward Mudigere), Dakshina Kannada",
        "category": "Plantation",
        "price": "₹2.90 Crore",
        "extent": "12 Acres boundary / 7 Acres 66 Cents recorded",
        "remarks": "Areca, coconut, rubber, pepper, and natural stream.",
        "status": "Lead / Inquiry",
        "clients": [],
    },
]


def load_data() -> list[dict]:
    if os.path.exists(DATA_FILE):
        with open(DATA_FILE, "r", encoding="utf-8") as f:
            return json.load(f)
    return DEFAULT_LISTINGS.copy()


def save_data(listings: list[dict]) -> None:
    with open(DATA_FILE, "w", encoding="utf-8") as f:
        json.dump(listings, f, indent=2, ensure_ascii=False)


def build_wa_url(phone: str, message: str) -> str:
    digits = "".join(ch for ch in phone if ch.isdigit())
    if len(digits) == 10:
        digits = "91" + digits
    return f"https://wa.me/{digits}?text={urllib.parse.quote(message)}"


def wa_location_msg(client_name: str, prop: dict) -> str:
    return (
        f"Hello {client_name}, thank you for connecting with PraNira Estates regarding "
        f"Property ID {prop['property_id']} ({prop['title']} in {prop['location']}). "
        f"As per our policy, we share the approximate area location prior to the site visit. "
        f"Please let us know your preferred date and time so our team can coordinate the visit."
    )


def wa_followup_msg(client_name: str, prop: dict) -> str:
    return (
        f"Hello {client_name}, following up on your inquiry/visit for Property ID "
        f"{prop['property_id']} ({prop['title']}, {prop['location']} — {prop['price']}). "
        f"Let us know if you have any questions or would like to discuss next steps. "
        f"— PraNira Estates"
    )


st.set_page_config(
    page_title="PraNira Estates CRM",
    page_icon="🏡",
    layout="wide",
)

if "listings" not in st.session_state:
    st.session_state.listings = load_data()

listings: list[dict] = st.session_state.listings

st.title("PraNira Estates CRM")
st.caption("Your Property. Our Priority.  •  Active Listings & Client Visit Tracker")

# Sidebar: Export JSON backup
with st.sidebar:
    st.header("Data & Backup")
    st.download_button(
        label="Download JSON Backup",
        data=json.dumps(listings, indent=2, ensure_ascii=False),
        file_name="pranira_crm_backup.json",
        mime="application/json",
        use_container_width=True,
    )
    uploaded = st.file_uploader("Restore JSON Backup", type=["json"])
    if uploaded is not None:
        if st.button("Apply Restored Backup", use_container_width=True):
            st.session_state.listings = json.load(uploaded)
            save_data(st.session_state.listings)
            st.success("Backup restored!")
            st.rerun()

# KPI Row
total_listings = len(listings)
all_assignments = [
    (p, c) for p in listings for c in p.get("clients", [])
]
unique_clients = len({c["phone"].strip() for _, c in all_assignments if c.get("phone")})
scheduled_visits = sum(1 for _, c in all_assignments if c["status"] == "Visit Scheduled")
completed_visits = sum(1 for _, c in all_assignments if c["status"] == "Visited")

k1, k2, k3, k4 = st.columns(4)
k1.metric("Active Listings", total_listings)
k2.metric("Active Clients", unique_clients)
k3.metric("Visits Scheduled", scheduled_visits)
k4.metric("Site Visited", completed_visits)

tab_listings, tab_clients = st.tabs(["Active Listings", "Active Clients"])

# ==========================================
# TAB 1: ACTIVE LISTINGS
# ==========================================
with tab_listings:
    f1, f2 = st.columns([2, 1])
    search_q = f1.text_input("Search by Property ID, Title, Location, or Client", key="search_listings")
    status_filter = f2.selectbox("Filter by Status", ["All"] + STATUS_OPTIONS, key="filter_listings")

    # Add New Listing Expander
    with st.expander("+ Add New Property Listing"):
        with st.form("add_listing_form", clear_on_submit=True):
            c1, c2, c3 = st.columns(3)
            new_id = c1.text_input("Property ID *", placeholder="e.g., 6815")
            new_category = c2.text_input("Category", placeholder="e.g., Plantation / Residential Site")
            new_status = c3.selectbox("Initial Status", STATUS_OPTIONS)

            c4, c5 = st.columns(2)
            new_title = c4.text_input("Property Title *", placeholder="e.g., 5-Acre Areca Plantation")
            new_location = c5.text_input("Location *", placeholder="e.g., Mudigere, Chikkamagaluru")

            c6, c7 = st.columns(2)
            new_price = c6.text_input("Asking Price", placeholder="e.g., ₹2.00 Crore (Negotiable)")
            new_extent = c7.text_input("Extent / Size", placeholder="e.g., 3 Acres")

            new_remarks = st.text_area("Remarks / Key Highlights")

            if st.form_submit_button("Save Property Listing"):
                if not new_id.strip() or not new_title.strip():
                    st.error("Property ID and Title are required.")
                else:
                    listings.insert(
                        0,
                        {
                            "property_id": new_id.strip(),
                            "title": new_title.strip(),
                            "location": new_location.strip(),
                            "category": new_category.strip() or "Property",
                            "price": new_price.strip(),
                            "extent": new_extent.strip(),
                            "remarks": new_remarks.strip(),
                            "status": new_status,
                            "clients": [],
                        },
                    )
                    save_data(listings)
                    st.success(f"Added Property ID {new_id.strip()}")
                    st.rerun()

    st.divider()

    # Render Listings
    for idx, prop in enumerate(listings):
        q = search_q.strip().lower()
        client_blob = " ".join(
            f"{c['name']} {c['phone']}" for c in prop.get("clients", [])
        ).lower()
        matches_q = (
            not q
            or q in prop["property_id"].lower()
            or q in prop["title"].lower()
            or q in prop["location"].lower()
            or q in prop.get("remarks", "").lower()
            or q in client_blob
        )
        matches_status = (status_filter == "All") or (prop["status"] == status_filter)
        if not (matches_q and matches_status):
            continue

        with st.container(border=True):
            top_l, top_r = st.columns([4, 1])
            with top_l:
                st.subheader(f"ID: {prop['property_id']} — {prop['title']}")
                st.write(
                    f"**Location:** {prop['location']}  |  "
                    f"**Price:** {prop['price'] or '—'}  |  "
                    f"**Extent:** {prop.get('extent') or '—'}  |  "
                    f"**Category:** {prop.get('category') or '—'}"
                )
                if prop.get("remarks"):
                    st.write(f"**Remarks:** {prop['remarks']}")
            with top_r:
                new_p_status = st.selectbox(
                    "Status",
                    STATUS_OPTIONS,
                    index=STATUS_OPTIONS.index(prop["status"]) if prop["status"] in STATUS_OPTIONS else 0,
                    key=f"pstatus_{prop['property_id']}_{idx}",
                )
                if new_p_status != prop["status"]:
                    prop["status"] = new_p_status
                    save_data(listings)
                    st.rerun()

                if st.button("Delete Listing", key=f"del_p_{prop['property_id']}_{idx}"):
                    listings.pop(idx)
                    save_data(listings)
                    st.rerun()

            # Assigned Clients Section
            clients = prop.get("clients", [])
            st.markdown(f"**Assigned Clients ({len(clients)})**")
            for c_idx, client in enumerate(clients):
                cl1, cl2, cl3, cl4, cl5 = st.columns([2.2, 1.5, 1.5, 1.2, 1.2])
                cl1.write(f"**{client['name']}**  \n{client['phone']}  \nVisit: {client.get('visit_date') or 'TBD'}")

                new_c_status = cl2.selectbox(
                    "Client Status",
                    STATUS_OPTIONS,
                    index=STATUS_OPTIONS.index(client["status"]) if client["status"] in STATUS_OPTIONS else 0,
                    key=f"cs_{idx}_{c_idx}",
                    label_visibility="collapsed",
                )
                if new_c_status != client["status"]:
                    client["status"] = new_c_status
                    save_data(listings)
                    st.rerun()

                cl3.link_button(
                    "WA: Approx. Loc",
                    build_wa_url(client["phone"], wa_location_msg(client["name"], prop)),
                    use_container_width=True,
                )
                cl4.link_button(
                    "WA: Follow-Up",
                    build_wa_url(client["phone"], wa_followup_msg(client["name"], prop)),
                    use_container_width=True,
                )
                if cl5.button("Remove", key=f"rm_c_{idx}_{c_idx}", use_container_width=True):
                    prop["clients"].pop(c_idx)
                    save_data(listings)
                    st.rerun()

            # Assign Client Form
            with st.expander(f"+ Assign Client to ID {prop['property_id']}"):
                with st.form(f"assign_client_{idx}", clear_on_submit=True):
                    ac1, ac2, ac3, ac4 = st.columns(4)
                    c_name = ac1.text_input("Client Name *")
                    c_phone = ac2.text_input("Phone / WhatsApp *", placeholder="+91 98450 XXXXX")
                    c_date = ac3.date_input("Visit Date", value=date.today())
                    c_status = ac4.selectbox("Visit Status", STATUS_OPTIONS)
                    c_note = st.text_input("Client Notes / Requirements")

                    if st.form_submit_button("Assign Client"):
                        if not c_name.strip() or not c_phone.strip():
                            st.error("Client Name and Phone are required.")
                        else:
                            prop.setdefault("clients", []).append(
                                {
                                    "name": c_name.strip(),
                                    "phone": c_phone.strip(),
                                    "visit_date": str(c_date),
                                    "status": c_status,
                                    "note": c_note.strip(),
                                }
                            )
                            save_data(listings)
                            st.success(f"Assigned {c_name.strip()} to ID {prop['property_id']}")
                            st.rerun()

# ==========================================
# TAB 2: ACTIVE CLIENTS
# ==========================================
with tab_clients:
    cq = st.text_input("Search Clients by Name, Phone, or Property ID", key="search_clients").strip().lower()

    grouped: dict[str, dict] = {}
    for prop in listings:
        for client in prop.get("clients", []):
            key = client["phone"].strip()
            if key not in grouped:
                grouped[key] = {
                    "name": client["name"],
                    "phone": client["phone"],
                    "properties": [],
                }
            grouped[key]["properties"].append((prop, client))

    if not grouped:
        st.info("No clients assigned yet. Go to **Active Listings** and click **+ Assign Client** on any property.")
    else:
        for phone_key, info in grouped.items():
            prop_ids_blob = " ".join(p["property_id"] for p, _ in info["properties"]).lower()
            if cq and cq not in info["name"].lower() and cq not in info["phone"].lower() and cq not in prop_ids_blob:
                continue

            with st.container(border=True):
                st.subheader(f"{info['name']}  •  {info['phone']}")
                for prop, client in info["properties"]:
                    r1, r2, r3, r4 = st.columns([3, 1.5, 1.5, 1.5])
                    r1.write(
                        f"**ID {prop['property_id']}:** {prop['title']} ({prop['location']})  \n"
                        f"Status: `{client['status']}`  |  Visit Date: {client.get('visit_date') or 'TBD'}"
                    )
                    r2.write(client.get("note") or "—")
                    r3.link_button(
                        "WA: Approx. Loc",
                        build_wa_url(info["phone"], wa_location_msg(info["name"], prop)),
                        use_container_width=True,
                    )
                    r4.link_button(
                        "WA: Follow-Up",
                        build_wa_url(info["phone"], wa_followup_msg(info["name"], prop)),
                        use_container_width=True,
                    )
