===Приклад використання вказаного API за допомогою програми оболонки.===

import requests

import ast



base_url = "https://developers.zomato.com/api/v2.1/"



class Zomato:

    def __init__(self, config):
        self.user_key = config["user_key"]

    def get_city_ID(self, city_name):
        """
        Takes City Name as input.
        Returns the ID for the city given as input.
        """
        if city_name.isalpha() == False:
            raise ValueError('InvalidCityName')
        city_name = city_name.split(' ')
        city_name = '%20'.join(city_name)
        headers = {'Accept': 'application/json', 'user-key': self.user_key}
        r = (requests.get(base_url + "cities?q=" + city_name, headers=headers).content).decode("utf-8")
        a = ast.literal_eval(r)

        if len(a['location_suggestions']) == 0:
            raise Exception('invalid_city_name')
        elif 'name' in a['location_suggestions'][0]:
            city_name = city_name.replace('%20', ' ')
            if str(a['location_suggestions'][0]['name']).lower() == str(city_name).lower():
                return a['location_suggestions'][0]['id']
            else:
                raise ValueError('InvalidCityId')

if __name__ == "__main__":
    
    config={"user_key":"91657ee651c5913aae2a61747888e59f "}
    
    info = Zomato(config)
   
    city = "London"
    
    print(info.get_city_ID(city))