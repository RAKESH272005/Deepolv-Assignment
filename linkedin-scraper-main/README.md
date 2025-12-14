

This project is a LinkedIn Scraper built using Selenium for web scraping and FastAPI for serving the scraped data via RESTful APIs. It allows users to fetch detailed profile and company information from LinkedIn based on the provided LinkedIn ID.




3. Install Dependencies
   - Install the required packages by running `pip install -r requirements.txt`.



### Obtaining LinkedIn Access Token with Cookie-Editor

To fetch data using the LinkedIn Scraper, you'll need a LinkedIn access token. The following steps will guide you through obtaining this token using the Cookie-Editor browser addon:

#### Step 1: Install Cookie-Editor

#### Step 2: Access LinkedIn

- **Log into LinkedIn**: Open your browser and log into your LinkedIn account as you normally would.

#### Step 3: Open Cookie-Editor

- **Launch Cookie-Editor**: Once logged in, click on the Cookie-Editor icon in your browser's toolbar to open the addon.

#### Step 4: Find the Access Token

- **Search for Access Token**: In the Cookie-Editor interface, look for a cookie named `li_at` or similar. This cookie contains your LinkedIn access token.
![LinkedIn Cookie-Editor](https://i.imgur.com/JzdNF3n.png "Linkedin access token")
- **Copy the Token**: Click on the `li_at` cookie to view its details, and copy the value. This is your LinkedIn access token.
- **Copy the expiration time**: Convert the Expiration time into numeric format (timestamp) like `1743212774.0` , and copy the value. This is your LinkedIn access token expiration time.



## Usage

To start the server, run the following command in the root directory of the project:


python run.py


This command will start the Uvicorn server and make the API accessible on `http://localhost:8000/docs` by default.

## API Endpoints

The LinkedIn Scraper offers endpoints for retrieving detailed profile and company information from LinkedIn. Here's what you can expect from each:

### Profile Data

- **GET** `/profile-data/{linkedin_id}`
  - Fetches profile information for the specified LinkedIn ID.
  - **Path Parameters:**
    - `linkedin_id`: The unique LinkedIn ID of the profile.
  - **Response:** JSON object containing the profile information as per the provided format.
  - **Response Format:**
    ```json
    {
      "linkedin_id": "string",
      "name": "string",
      "headline": "string",
      "education": {
        "positions": ["string"],
        "institutions": ["string"],
        "dates": ["string"]
      },
      "experience": {
        "positions": ["string"],
        "institutions": ["string"],
        "dates": ["string"]
      }
    }
    ```
  - The `education` and `experience` fields are objects that include arrays of strings for positions, institutions, and dates, providing a concise summary of the individual's educational background and work history.

### Company Data

- **GET** `/company-data/{linkedin_id}`
  - Fetches company information based on the given LinkedIn ID.
  - **Path Parameters:**
    - `linkedin_id`: The unique LinkedIn ID of the company.
  - **Response:** JSON object containing the company information as structured below.
  - **Response Format:**
    ```json
    {
      "linkedin_id": "string",
      "name": "string",
      "industry": "string",
      "about": "string"
    }
    ```
  - This format outlines the company's LinkedIn ID, name, industry sector, and a brief description of the company in the `about` field.

## Error Handling

Error handling is consistent across endpoints, aiming to provide meaningful feedback in case of failures:

- **Example Error Response:**

  ```json
  {
    "detail": "Error fetching profile details"
  }
  ```
  This response is returned with an HTTP status code of 500, indicating a server-side error during data fetching, along with a detail message explaining the error.

## Notes

- Ensure that the LinkedIn access token is valid and not expired to avoid authentication errors.

## Project Structure

- `api/routes.py` - Contains api routes.
- `services/candidate_scraper.py` - contians the scraping function for individuals profiles.
- `services/company_scraper.py` - contians the scraping function for companies profiles.
- `services/scraping_utils.py` - contians the functions and options used in the scraping process for both profiles and companies.

