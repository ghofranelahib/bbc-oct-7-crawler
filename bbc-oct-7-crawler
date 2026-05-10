import requests
from bs4 import BeautifulSoup
from urllib.parse import urljoin
import os

def simple_crawler(search_query, save_folder):
    visited_links = set()  # Track visited links to avoid duplicates
    page_number = 1

    while True:
        page_url = f'https://www.bbc.com/search?q={search_query}&page={page_number}'
        response = requests.get(page_url)
        if response.status_code == 200:
            soup = BeautifulSoup(response.text, 'html.parser')
            article_links = []

            # Find article links
            for link in soup.find_all('a', href=True):
                href = link.get('href')
                if "/articles/" in href and href not in visited_links:
                    full_url = urljoin(page_url, href)
                    visited_links.add(full_url)
                    article_links.append(full_url)
                    print(f'Found link: {full_url}')

            print(f'Found {len(article_links)} article links on this page.')

            # Fetch articles
            for article_url in article_links:
                print(f'Fetching article: {article_url}')
                article_response = requests.get(article_url)
                if article_response.status_code == 200:
                    article_soup = BeautifulSoup(article_response.text, 'html.parser')

                    # Extract only the relevant content
                    paragraphs = article_soup.find_all('p')  # Get all paragraph tags
                    article_text = []

                    # Include only desired paragraphs
                    for p in paragraphs:
                        # Check for unwanted classes or attributes
                        if not p.get('data-testid') == "card-description" and "sc-ae29827d-0" not in p['class']:
                            article_text.append(p.get_text(strip=True))

                    # Join the relevant text
                    article_text = '\n'.join(article_text)

                    # Get the headline for the filename and include it in the text
                    headline = article_soup.find('h1').get_text(strip=True)
                    article_text_with_headline = f"{headline}\n\n{article_text}"

                    # Clean up unwanted text
                    unwanted_phrases = [
                        "BBC Hampshire & Isle of Wight",
                        "Facebook", "X (Twitter)", "Instagram",
                        "TheBBCisnot responsible for the content of external sites."
                    ]

                    # Remove each unwanted phrase from the article text
                    for phrase in unwanted_phrases:
                        article_text_with_headline = article_text_with_headline.replace(phrase, "")

                    # Remove any excessive whitespace
                    article_text_with_headline = "\n".join(line.strip() for line in article_text_with_headline.splitlines() if line.strip())

                    # Get the safe filename
                    filename = f"{headline}.txt".replace('/', '_').replace('\\', '_')[:255]
                    full_path = os.path.join(save_folder, filename)

                    # Check if the file already exists
                    if not os.path.exists(full_path):
                        with open(full_path, 'w', encoding='utf-8') as file:
                            file.write(article_text_with_headline.strip())
                        print(f'Saved: {full_path}')
                    else:
                        print(f'Skipped: {full_path} already exists.')
                else:
                    print(f'Error: Failed to fetch {article_url} with status code {article_response.status_code}')

            # Check if there are more pages to fetch
            if soup.find('a', class_='pagination-next'):
                page_number += 1  # Go to the next page
                print(f'Going to next page: {page_number}')
            else:
                print('No more pages to fetch.')
                break
        else:
            print(f'Error: Failed to fetch {page_url} with status code {response.status_code}')
            break

if __name__ == "__main__":
    search_queries = [
        "Palestine", "Israel", "October 7", "Gaza", 
        "Palestinian", "Israeli", "Jew", 
        "Arab", "Palestinians", "Israelis", "Jews", "Arabs", "Arabic", "Hebrew"
    ]
    
    # Specify the path to your folder
    save_folder = os.path.join(os.path.expanduser("~"), "Desktop", "BBC_Articles")
    
    # Create the directory if it doesn't exist
    os.makedirs(save_folder, exist_ok=True)

    for search_query in search_queries:
        print(f"processing {search_query}")
        simple_crawler(search_query, save_folder)
